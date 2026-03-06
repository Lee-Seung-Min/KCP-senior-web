<script>
  import { onMount, tick, createEventDispatcher } from "svelte";
  import { apiServerAddr } from "$lib/js/urlAddr";

  /**
   * Props
   * - open: 모달 열림/닫힘
   * - target: 결제 대상(dgns) (dgnsId, dgnsShpName, dgnsRsvDttm 등)
   * - payMethod: 기본 "card"
   */
  export let open = false;
  export let target = null;
  export let payMethod = "card";

  const dispatch = createEventDispatcher();

  let payReq = null; // /kcp/request 응답(resultVO)
  let loading = false;
  let error = "";
  let kcpFormEl;
  let kcpReady = false;

  // redirect_url은 KCP 승인 후 돌아올 URL(서버 approve가 처리 후 redirect)
  let redirectUrl = "";

  export let showUI = true; // 모달 UI 숨길지 여부

  // 결제 준비만 (fetch + hidden form 채우기)
  export async function prefetch(t) {
    target = t;
    open = true; // preparePayment가 돌게 트리거
    await tick(); // DOM 안정화
  }

  // 준비된 상태에서 KCP 실행만 (클릭 이벤트에서 호출!)
  export function execPay() {
    payNow();
  }

  function close() {
    open = false;
    dispatch("close");
  }

  function fmtWon(v) {
    const n = Number(v ?? 0);
    return n.toLocaleString("ko-KR") + "원";
  }

  function loadScriptOnce(src) {
    return new Promise((resolve, reject) => {
      const existed = document.querySelector(`script[src="${src}"]`);
      if (existed) return resolve(true);

      const s = document.createElement("script");
      s.src = src;
      s.async = true;
      s.onload = () => resolve(true);
      s.onerror = reject;
      document.head.appendChild(s);
    });
  }

  function setField(form, name, value) {
    const el = form?.elements?.namedItem(name);
    if (!el) {
      console.warn("[KCP] field not found:", name);
      return;
    }
    el.value = value ?? "";
  }

  async function preparePayment() {
    if (!open) return;
    if (!target?.dgnsId) {
      error = "결제 대상 정보가 없습니다.";
      return;
    }

    payReq = null;
    error = "";
    loading = true;

    redirectUrl = `/dgns/uaDgnsDtl?dgnsId=${target.dgnsId}`;

    try {
      const jwt = localStorage.getItem("userJwt");

      const res = await fetch(apiServerAddr + "/v1/pay/ext/kcp/request", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          "bizportal-access-token": jwt,
        },
        body: JSON.stringify({
          payMethod,
          dgnsId: String(target.dgnsId),
          drcpId: null,
        }),
      });

      if (!res.ok) throw new Error("HTTP " + res.status);

      const json = await res.json();
      payReq = json.resultVO;

      // hidden form DOM 보장
      await tick();

      // hidden form 채우기
      setField(kcpFormEl, "mbr_id", payReq.mbrId);
      setField(kcpFormEl, "mbr_name", payReq.mbrName);
      setField(kcpFormEl, "mbr_phone", payReq.mbrPhone);

      setField(kcpFormEl, "shop_id", payReq.shopId);
      setField(kcpFormEl, "dgns_id", payReq.dgnsId);
      setField(kcpFormEl, "drcp_id", payReq.drcpId || "");

      setField(kcpFormEl, "ordr_idxx", payReq.orderId);
      setField(kcpFormEl, "good_name", payReq.goodName);
      setField(kcpFormEl, "good_mny", payReq.goodMoney);

      setField(kcpFormEl, "site_cd", payReq.siteCode);
      setField(kcpFormEl, "site_name", payReq.siteName);
      setField(kcpFormEl, "pay_method", payReq.payMethod);

      // ✅ 여기 “redirect_url”은 네 서버 approve에서 사용하려는 값
      setField(kcpFormEl, "redirect_url", redirectUrl);

      dispatch("ready", { payReq });
    } catch (e) {
      console.error(e);
      error = "결제 정보를 불러오지 못했습니다.";
      dispatch("error", { error: String(e?.message ?? e) });
    } finally {
      loading = false;
    }
  }

  function payNow() {
    if (!kcpReady) {
      alert("결제 모듈을 불러오는 중입니다. 잠시 후 다시 시도해주세요.");
      return;
    }
    if (loading) return;
    if (!payReq?.orderId) {
      alert("결제 정보가 없습니다. 다시 시도해주세요.");
      return;
    }

    // 모달 닫고 실행(팝업 차단 최소화 위해 사용자 클릭 이벤트 내부에서)
    open = false;

    try {
      window.jsf__pay(document.order_info);
      dispatch("pay", { payReq });
    } catch (e) {
      // KCP 정상 종료 throw 케이스가 있을 수 있음
      console.warn("[KCP] pay execute threw", e);
    }
  }

  // open이 true로 바뀔 때마다 결제 준비
  $: if (open) {
    preparePayment();
  }

  onMount(async () => {
    // KCP 콜백/실행 함수는 전역에 있어야 하는 케이스가 많아서 여기서만 등록
    if (!window.m_Completepayment) {
      window.m_Completepayment = function (FormOrJson, closeEvent) {
        var frm = document.order_info;
        // GetField는 KCP 스크립트에 의해 제공되는 함수
        GetField(frm, FormOrJson);

        if (frm.res_cd.value == "0000") {
          frm.submit();
        } else {
          alert("[" + frm.res_cd.value + "] " + frm.res_msg.value);
          closeEvent();
        }
      };
    }

    if (!window.jsf__pay) {
      window.jsf__pay = function (form) {
        try {
          KCP_Pay_Execute_Web(form);
        } catch (e) {
          // 정상종료 throw 케이스 있음
        }
      };
    }

    try {
      // 운영/테스트 스크립트 분기하고 싶으면 props로 받아도 됨
      await loadScriptOnce("https://testspay.kcp.co.kr/plugin/kcp_spay_hub.js");
      kcpReady = true;
    } catch (e) {
      console.error("[KCP] script load fail", e);
      kcpReady = false;
    }
  });
</script>

<form
  bind:this={kcpFormEl}
  name="order_info"
  method="post"
  action={apiServerAddr + "/v1/pay/ext/kcp/approve"}
  style="display:none;"
>
  <input type="hidden" name="site_cd" value="" />
  <input type="hidden" name="site_name" value="" />
  <input type="hidden" name="pay_method" value="" />

  <input type="hidden" name="mbr_id" value="" />
  <input type="hidden" name="mbr_name" value="" />
  <input type="hidden" name="mbr_phone" value="" />

  <input type="hidden" name="shop_id" value="" />
  <input type="hidden" name="dgns_id" value="" />
  <input type="hidden" name="drcp_id" value="" />

  <input type="hidden" name="ordr_idxx" value="" />
  <input type="hidden" name="good_name" value="" />
  <input type="hidden" name="good_mny" value="" />

  <input type="hidden" name="res_cd" value="" />
  <input type="hidden" name="res_msg" value="" />
  <input type="hidden" name="enc_info" value="" />
  <input type="hidden" name="enc_data" value="" />
  <input type="hidden" name="tran_cd" value="" />
  <input type="hidden" name="redirect_url" value="" />
</form>

{#if open && showUI}
  <div class="pay_backdrop" on:click={close}>
    <div class="pay_modal" on:click|stopPropagation>
      <div class="pay_head">
        <div class="pay_title_box">
          <div class="pay_badge">결제 확인</div>
          <h3 class="pay_title">진료비 결제</h3>
        </div>
        <button
          class="pay_close"
          type="button"
          aria-label="닫기"
          on:click={close}>✕</button
        >
      </div>

      <div class="pay_body">
        {#if loading}
          <div class="pay_skeleton">
            <div class="sk_line w80"></div>
            <div class="sk_line w90"></div>
            <div class="sk_line w60"></div>
          </div>
          <p class="pay_hint">결제 정보를 불러오는 중...</p>
        {:else if error}
          <p class="pay_error">{error}</p>
          <p class="pay_hint">네트워크 상태를 확인 후 다시 시도해주세요.</p>
        {:else}
          <div class="pay_card">
            <div class="pay_row">
              <div class="pay_label">병원</div>
              <div class="pay_value">{target?.dgnsShpName ?? "-"}</div>
            </div>

            <div class="pay_row">
              <div class="pay_label">진료 일시</div>
              <div class="pay_value">{target?.dgnsRsvDttm ?? "-"}</div>
            </div>

            <div class="pay_divider"></div>

            <div class="pay_row pay_total">
              <div class="pay_label">결제 금액</div>
              <div class="pay_value pay_money">{fmtWon(payReq?.goodMoney)}</div>
            </div>
          </div>

          <p class="pay_hint">결제하기를 누르면 KCP 결제창이 열립니다.</p>
        {/if}
      </div>

      <div class="pay_foot">
        <button class="pay_btn ghost" type="button" on:click={close}
          >취소</button
        >
        <button
          class="pay_btn primary"
          type="button"
          disabled={loading || !!error || !payReq || !kcpReady}
          on:click={payNow}
        >
          결제하기
        </button>
      </div>
    </div>
  </div>
{/if}

<style>
  /* 네가 쓰던 스타일 거의 그대로 */
  .pay_backdrop {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.45);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 9999;
    padding: 18px;
    backdrop-filter: blur(2px);
  }
  .pay_modal {
    width: 100%;
    max-width: 420px;
    background: #fff;
    border-radius: 18px;
    box-shadow: 0 18px 50px rgba(0, 0, 0, 0.28);
    overflow: hidden;
    animation: payPop 0.14s ease-out;
  }
  @keyframes payPop {
    from {
      transform: translateY(8px);
      opacity: 0.85;
    }
    to {
      transform: translateY(0);
      opacity: 1;
    }
  }

  .pay_head {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    padding: 16px 16px 10px;
    border-bottom: 1px solid rgba(0, 0, 0, 0.08);
  }
  .pay_title_box {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }
  .pay_badge {
    width: fit-content;
    padding: 5px 10px;
    border-radius: 999px;
    font-size: 12px;
    font-weight: 900;
    color: #003c81;
    background: rgba(0, 60, 129, 0.1);
  }
  .pay_title {
    margin: 0;
    font-size: 17px;
    font-weight: 900;
    color: rgba(0, 0, 0, 0.86);
    letter-spacing: -0.2px;
  }
  .pay_close {
    width: 34px;
    height: 34px;
    border: none;
    background: transparent;
    font-size: 18px;
    cursor: pointer;
    color: rgba(0, 0, 0, 0.55);
  }

  .pay_body {
    padding: 14px 16px 10px;
  }
  .pay_card {
    border: 1px solid rgba(0, 0, 0, 0.1);
    border-radius: 14px;
    padding: 12px;
    background: #fbfbfd;
  }
  .pay_row {
    display: flex;
    justify-content: space-between;
    gap: 12px;
    padding: 10px 4px;
  }
  .pay_label {
    min-width: 78px;
    font-size: 13px;
    font-weight: 800;
    color: rgba(0, 0, 0, 0.55);
  }
  .pay_value {
    flex: 1;
    text-align: right;
    font-size: 14px;
    font-weight: 900;
    color: rgba(0, 0, 0, 0.82);
    word-break: break-word;
  }
  .pay_divider {
    height: 1px;
    background: rgba(0, 0, 0, 0.08);
    margin: 6px 4px;
  }
  .pay_money {
    font-size: 16px;
    font-weight: 1000;
    color: #003c81;
  }

  .pay_hint {
    margin: 10px 4px 0;
    font-size: 12px;
    color: rgba(0, 0, 0, 0.55);
    line-height: 1.4;
  }
  .pay_error {
    margin: 0;
    font-size: 13px;
    font-weight: 900;
    color: #d92d20;
  }

  .pay_foot {
    display: flex;
    gap: 10px;
    padding: 14px 16px 16px;
    border-top: 1px solid rgba(0, 0, 0, 0.08);
  }
  .pay_btn {
    flex: 1;
    height: 44px;
    border-radius: 14px;
    border: none;
    cursor: pointer;
    font-size: 14px;
    font-weight: 1000;
  }
  .pay_btn.ghost {
    background: #f2f4f7;
    color: rgba(0, 0, 0, 0.72);
  }
  .pay_btn.primary {
    background: #003c81;
    color: #fff;
  }
  .pay_btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  .pay_skeleton {
    border: 1px solid rgba(0, 0, 0, 0.1);
    border-radius: 14px;
    padding: 12px;
    background: #fbfbfd;
  }
  .sk_line {
    height: 12px;
    border-radius: 8px;
    background: rgba(0, 0, 0, 0.08);
    margin: 10px 0;
    position: relative;
    overflow: hidden;
  }
  .sk_line::after {
    content: "";
    position: absolute;
    inset: 0;
    transform: translateX(-100%);
    background: linear-gradient(
      90deg,
      transparent,
      rgba(255, 255, 255, 0.6),
      transparent
    );
    animation: sk 1.1s infinite;
  }
  @keyframes sk {
    to {
      transform: translateX(100%);
    }
  }
  .w60 {
    width: 60%;
  }
  .w80 {
    width: 80%;
  }
  .w90 {
    width: 90%;
  }
</style>
