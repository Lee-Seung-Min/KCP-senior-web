<!--  회원 진료 결제  -->
<script>
    // @ts-nocheck
    import { onMount } from "svelte";
    import Nav from "$lib/sub/nav/Nav.svelte";
    import PageLoader from "$lib/sub/PageLoader.svelte";
    import { goto } from "$app/navigation";
    import { page } from "$app/stores";
    import { getAPI } from "$lib/js/getAPI";
    import { postAPI } from "$lib/js/postAPI";
    import { adminUrlAddr } from "$lib/js/urlAddr";
    import { useDgnsInfo } from "$lib/store/pay/useDgnsInfo";
    import { decrypt } from "$lib/js/aes256";
    import KCPPayModal from "$lib/sub/pay/widgets/KCPPayModal.svelte";

    const CARD_STORAGE_KEY = "card_list";
    const userType = "member";

    let dgnsId;
    let isLoading = true;

    // 진료/병원 정보
    let dgnsInfo = {};
    let hospitalName = "";
    let deptName = "";
    let amount = 0;

    //mpay_id
    let mpayId = "";

    // 결제수단
    let paymentMethod = ""; // card | account

    // 병원 계좌 정보 (useDgnsInfo에서 가져옴)
    let hsptBankInfo = null;

    let showPayModal = false;
    let payTarget = null;
    let kcpReady = false;
    let kcpModalRef;

    onMount(async () => {
        dgnsId = $page.url.searchParams.get("dgnsId");

        if (!dgnsId) {
            alert("진료 정보를 찾을 수 없습니다.");
            goto("/");
            return;
        }

        await loadDgnsInfo();
        await loadHsptBankInfo();

        try {
            await loadScript(
                "https://testspay.kcp.co.kr/plugin/kcp_spay_hub.js",
            );
            kcpReady = true;
        } catch (e) {
            console.error("[KCP] script load fail", e);
            kcpReady = false;
        }

        isLoading = false;
    });

    async function loadDgnsInfo() {
        try {
            const url = `${adminUrlAddr}/v1/mpay/selectMobileDgnsPayinfo`;
            const jsonStr = JSON.stringify({ dgnsId });
            const res = await postAPI(url, jsonStr);

            if (res && res.resultVO) {
                dgnsInfo = res.resultVO;
                dgnsInfo.dgnsId = dgnsId;
                hospitalName = dgnsInfo.shpNam || "병원명";
                deptName = dgnsInfo.deptNam || "진료과";
                amount = dgnsInfo.dgnsPay || 0;
                mpayId = dgnsInfo.mpayId;
            }
        } catch (error) {
            console.error("진료 정보 로드 실패:", error);
            alert("진료 정보를 불러오는데 실패했습니다.");
        }
    }

    async function loadHsptBankInfo() {
        if (!mpayId) return;

        try {
            const url = `${adminUrlAddr}/v1/mpay/selectHsptBank`;
            const jsonStr = JSON.stringify({ mpayId });
            const res = await postAPI(url, jsonStr);

            if (res && res.resultVO) {
                hsptBankInfo = res.resultVO;

                // 계좌번호 복호화
                if (hsptBankInfo.sdtlBankNum) {
                    hsptBankInfo.sdtlBankNum = decrypt(
                        hsptBankInfo.sdtlBankNum,
                    );
                }
            }
        } catch (error) {
            console.error("병원 계좌 정보 로드 실패:", error);
        }
    }

    async function openPayModal(dgns) {
        payTarget = dgns;
        showPayModal = true;
    }

    function closePayModal() {
        showPayModal = false;
    }

    function loadScript(src) {
        return new Promise((resolve, reject) => {
            const existed = document.querySelector(`script[src="${src}"]`);
            if (existed) return resolve();

            const s = document.createElement("script");
            s.src = src;
            s.async = true;
            s.onload = resolve;
            s.onerror = reject;
            document.head.appendChild(s);
        });
    }

    function goPay() {
        if (!payTarget?.dgnsId) return;

        // ✅ 다음 페이지에서 자동으로 결제창 띄우도록 플래그 저장
        sessionStorage.setItem("KCP_AUTO_PAY", "Y");
        sessionStorage.setItem("KCP_DGNS_ID", String(payTarget.dgnsId));

        // 결제 페이지로 이동 (너의 kcp 결제 페이지 라우트)
        goto("/mbr/uaPayKcp?dgnsId=" + payTarget.dgnsId);
    }

    async function handlePay() {
        // 결제 완료 처리 실행
        const completeResult = await goDgnsPayComplete();

        if (completeResult) {
            alert(`${amount.toLocaleString()}원 결제가 완료되었습니다.`);
            goto("/dgns/uaDgnsLst");
        }
    }

    function formatCardNumber(card) {
        const n1 = card.cardNo1 || "";
        const n4 = card.cardNo4 || "";
        if (!n1 && !n4) return card.plstCardNo || "";
        return `${n1} - **** - **** - ${n4}`;
    }

    function cardTypeLabel(card) {
        if (card.cardType === "CORPORATE") return "법인카드";
        return "개인카드";
    }

    async function goDgnsPayComplete() {
        isLoading = true;

        try {
            const url = `${adminUrlAddr}/v1/mpay/setPayComplete`;
            const jsonStr = JSON.stringify({ mpayId: dgnsInfo.mpayId });
            const res = await postAPI(url, jsonStr);

            if (res.code !== 0) {
                console.error("결제 완료 처리 실패:", res.resultVO?.ErrorMsg);
                alert(
                    res.resultVO?.ErrorMsg || "결제 완료 처리에 실패했습니다.",
                );
                return false;
            }

            // 진료 정보 갱신
            await loadDgnsInfo();
            return true;
        } catch (error) {
            console.error("결제 완료 처리 중 오류:", error);
            alert("결제 완료 처리 중 오류가 발생했습니다.");
            return false;
        } finally {
            isLoading = false;
        }
    }

    // async function get
</script>

<section>
    <Nav>병원 결제</Nav>

    {#if !isLoading}
        <section class="contents">
            <!-- 병원/결제 정보 박스 -->
            <div class="info-box">
                <div class="info-row">
                    <span class="label">병원명</span>
                    <span class="value">{hospitalName}</span>
                </div>
                <div class="info-row">
                    <span class="label">진료과</span>
                    <span class="value">{deptName}</span>
                </div>
                <div class="info-row">
                    <span class="label">진료비</span>
                    <span class="value">{amount.toLocaleString()}원</span>
                </div>
                <div class="info-row">
                    <span class="label">결제 금액</span>
                    <span class="value strong">{amount.toLocaleString()}원</span
                    >
                </div>
            </div>

            <!-- 결제수단 -->
            <div class="pay-box">
                <div class="section-title">결제수단</div>

                <div class="pay-method-buttons">
                    <button
                        type="button"
                        class="pay-method-btn {paymentMethod === 'card'
                            ? 'active'
                            : ''}"
                        on:click={async () => {
                            paymentMethod = "card";
                            await kcpModalRef?.prefetch(dgnsInfo);
                        }}
                    >
                        카드로 결제
                    </button>

                    <button
                        type="button"
                        class="pay-method-btn {paymentMethod === 'account'
                            ? 'active'
                            : ''}"
                        on:click={() => {
                            paymentMethod = "account";
                        }}
                    >
                        계좌이체로 결제
                    </button>
                </div>

                <!-- 카드 결제 선택 시 -->
                {#if paymentMethod === "card"}
                    <div class="card-pay-area">
                        <button
                            type="button"
                            class="btn-pay"
                            on:click={() => {
                                if (!kcpReady)
                                    return alert(
                                        "결제 모듈을 불러오는 중입니다. 잠시 후 다시 시도해주세요.",
                                    );
                                kcpModalRef?.execPay();
                            }}
                        >
                            {amount.toLocaleString()}원 결제하기
                        </button>
                        <p class="pay-hint">
                            카드 결제 진행 후 결제 완료 처리됩니다.
                        </p>
                    </div>
                {/if}

                <!-- 계좌번호로 결제 선택 시 -->
                {#if paymentMethod === "account"}
                    <div class="account-input-area">
                        {#if hsptBankInfo}
                            <div class="bank-info-display">
                                <div class="info-item">
                                    <span class="info-label">은행명</span>
                                    <span class="info-value"
                                        >{hsptBankInfo.sdtlBank}</span
                                    >
                                </div>
                                <div class="info-item">
                                    <span class="info-label">계좌번호</span>
                                    <span class="info-value"
                                        >{hsptBankInfo.sdtlBankNum}</span
                                    >
                                </div>
                            </div>
                            <p class="account-notice">
                                위 계좌로 입금 후 병원에 확인해주세요.
                            </p>
                        {:else}
                            <p class="no-account-info">
                                병원 계좌 정보가 없습니다.
                            </p>
                        {/if}
                    </div>
                {/if}
            </div>
        </section>
    {/if}

    {#if isLoading}
        <PageLoader />
    {/if}

    <KCPPayModal
        bind:this={kcpModalRef}
        bind:open={showPayModal}
        target={payTarget}
        showUI={false}
    />
</section>

<style>
    :global(:root) {
        --bg: #f3f5f7;
        --card: #ffffff;

        --text: #111827;
        --muted: #6b7280;

        --line: rgba(17, 24, 39, 0.08);

        /* ✅ point */
        --brand: #10a5d4;
        --brand-soft: rgba(16, 165, 212, 0.1);
        --brand-soft-2: rgba(16, 165, 212, 0.16);

        /* ✅ 토스 느낌: 그림자 거의 없음(정말 은은하게) */
        --shadow: 0 1px 2px rgba(17, 24, 39, 0.04),
            0 6px 16px rgba(17, 24, 39, 0.04);

        --radius-lg: 18px;
        --radius-md: 14px;
        --radius-sm: 12px;

        /* font size scale */
        --fs-xs: 12px;
        --fs-sm: 13px;
        --fs-md: 15px; /* 기본 본문 */
        --fs-lg: 17px; /* 섹션/버튼 */
        --fs-xl: 20px; /* 강조 텍스트 */
        --fs-xxl: 26px; /* 금액 */

        /* font weight */
        --fw-regular: 400;
        --fw-medium: 500;
        --fw-semibold: 600;
        --fw-bold: 700;
    }

    section {
        min-height: 100vh;
        background: var(--bg);
        color: var(--text);
        font-size: var(--font-base);
        line-height: 1.45;
    }

    /* layout */
    .contents {
        padding: 16px 16px 190px;
        max-width: 680px;
        margin: 0 auto;
    }

    /* cards */
    .info-box,
    .pay-box {
        background: var(--card);
        border: 1px solid var(--line);
        border-radius: var(--radius-lg);
        box-shadow: var(--shadow);
    }

    .info-box {
        padding: 14px 14px 10px;
        margin-bottom: 12px;
    }

    .pay-box {
        padding: 14px;
    }

    /* title */
    .section-title {
        font-size: var(--fs-lg); /* 17px */
        font-weight: var(--fw-semibold);
        letter-spacing: -0.2px;
        margin: 2px 2px 10px;
        padding: 6px 6px 10px;
        border-bottom: 1px solid rgba(17, 24, 39, 0.06);
    }

    /* info rows */
    .info-row {
        display: grid;
        grid-template-columns: 84px 1fr;
        align-items: center;
        gap: 10px;
        padding: 12px 10px;
    }

    .info-row + .info-row {
        border-top: 1px solid rgba(17, 24, 39, 0.06);
    }

    .info-row .label {
        font-size: var(--fs-sm); /* 13px */
        font-weight: var(--fw-medium);
        color: var(--muted);
    }

    .info-row .value {
        font-size: var(--fs-md); /* 15px */
        font-weight: var(--fw-semibold);
        color: var(--text);
        letter-spacing: -0.15px;
    }

    .info-row .value.strong {
        font-size: var(--fs-xxl); /* 26px */
        font-weight: var(--fw-bold);
        color: var(--brand);
        letter-spacing: -0.4px;
    }

    /* payment method: 토스 느낌 segmented */
    .pay-method-buttons {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 10px;
        padding: 6px 2px 2px;
        margin-bottom: 10px;
    }

    .pay-method-btn {
        padding: 12px 0;
        border-radius: 999px;
        border: 1px solid rgba(17, 24, 39, 0.1);
        background: #fff;
        font-size: var(--fs-md); /* 15px */
        font-weight: var(--fw-semibold);
        cursor: pointer;
        transition:
            background 0.12s ease,
            border-color 0.12s ease,
            transform 0.08s ease;
    }

    .pay-method-btn:active {
        transform: scale(0.99);
    }

    .pay-method-btn.active {
        background: var(--brand-soft);
        border-color: rgba(16, 165, 212, 0.35);
        color: var(--brand);
    }

    /* card pay */
    .card-pay-area {
        margin-top: 10px;
        padding: 0 2px;
        display: flex;
        flex-direction: column;
        gap: 8px;
    }

    /* ✅ 토스 느낌 메인 버튼: 솔리드 + 라운드 + 과한 그림자 없음 */
    .btn-pay {
        width: 100%;
        padding: 10px 0;
        margin: 3px 0;
        border-radius: 16px;
        border: 1px solid rgba(16, 165, 212, 0.35);
        background: var(--brand);
        color: #fff;
        font-size: var(--fs-lg); /* 17px */
        font-weight: var(--fw-bold);
        letter-spacing: -0.2px;
        cursor: pointer;
        box-shadow: 0 1px 2px rgba(17, 24, 39, 0.06); /* ✅ 아주 약하게 */
        transition:
            filter 0.12s ease,
            transform 0.08s ease;
    }

    .btn-pay:hover {
        filter: brightness(0.98);
    }

    .btn-pay:active {
        transform: scale(0.99);
        filter: brightness(0.95);
    }

    .pay-hint {
        margin: 0;
        text-align: center;
        font-size: var(--fs-sm); /* 13px */
        font-weight: var(--fw-medium);
        color: var(--muted);
    }

    /* account area */
    .account-input-area {
        margin-top: 10px;
        padding: 0 2px;
        display: flex;
        flex-direction: column;
        gap: 10px;
    }

    .bank-info-display {
        border: 1px solid rgba(17, 24, 39, 0.08);
        border-radius: var(--radius-lg);
        background: #fff;
        padding: 12px;
    }

    .info-item {
        display: grid;
        grid-template-columns: 84px 1fr;
        align-items: center;
        gap: 10px;
        padding: 10px 10px;
        border-radius: 14px;
        background: rgba(17, 24, 39, 0.02);
    }

    .info-item + .info-item {
        margin-top: 8px;
    }

    .info-label {
        font-size: var(--fs-sm); /* 13px */
        font-weight: var(--fw-medium);
        color: var(--muted);
    }

    .info-value {
        font-size: var(--fs-md);
        color: var(--text);
        font-weight: var(--fw-bold);
        text-align: right;
        word-break: break-all;
        letter-spacing: -0.2px;
    }

    /* notice pill */
    .account-notice {
        margin: 0;
        text-align: center;
        font-size: var(--fs-sm); /* 13px */
        font-weight: var(--fw-medium);
        color: var(--brand);
        background: var(--brand-soft);
        border: 1px solid rgba(16, 165, 212, 0.24);
        padding: 12px 14px;
        border-radius: 999px;
    }

    .no-account-info {
        margin: 0;
        text-align: center;
        font-size: var(--fs-sm); /* 13px */
        font-weight: var(--fw-medium);
        color: var(--muted);
    }

    /* small screens */
    @media (max-width: 420px) {
        .info-row,
        .info-item {
            grid-template-columns: 76px 1fr;
        }
        .info-row .value.strong {
            font-size: 22px;
        }
    }
</style>
