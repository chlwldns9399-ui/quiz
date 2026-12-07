<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>특수체육학 기말고사 모의고사 (8주차~14주차)</title>
  <!-- Tailwind CSS 로드 -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Pretendard / Inter 웹폰트 -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+KR:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Noto Sans KR"', 'Inter', 'sans-serif'],
          },
        },
      },
    };
  </script>
  <style>
    /* 부드러운 스크롤 및 커스텀 스크롤바 */
    html {
      scroll-behavior: smooth;
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased selection:bg-blue-100 selection:text-blue-900">

  <!-- 상단 고정 헤더 & 진행률 바 -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b border-slate-200 shadow-sm">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 py-3.5">
      <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
        <div>
          <div class="flex items-center gap-2">
            <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-bold bg-blue-600 text-white tracking-wide">
              SPECIAL PE EXAM
            </span>
            <span class="text-xs font-medium text-slate-500">8주차 ~ 14주차 범위</span>
          </div>
          <h1 class="text-lg sm:text-xl font-extrabold text-slate-900 mt-1">
            특수체육학 기말고사 인터랙티브 모의고사
          </h1>
        </div>

        <!-- 상단 상태 요약 및 주요 액션 버튼 -->
        <div class="flex items-center gap-2 self-start sm:self-center">
          <div class="text-right mr-2 hidden md:block">
            <div class="text-xs text-slate-500">객관식 풀이 진행률</div>
            <div class="text-sm font-bold text-slate-800" id="headerProgressText">0 / 20 문항 (0%)</div>
          </div>
          <button
            type="button"
            onclick="gradeQuiz()"
            class="px-4 py-2 rounded-xl bg-blue-600 hover:bg-blue-700 active:scale-[0.99] text-white text-sm font-semibold shadow-sm transition cursor-pointer"
          >
            채점하기
          </button>
          <button
            type="button"
            onclick="openConfirmModal()"
            class="px-3.5 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-sm font-semibold transition cursor-pointer"
          >
            초기화
          </button>
        </div>
      </div>

      <!-- 실시간 진행률 프로그레스 바 -->
      <div class="mt-3">
        <div class="flex justify-between items-center text-xs text-slate-500 mb-1 md:hidden">
          <span>객관식 진행률</span>
          <span class="font-semibold text-slate-700" id="mobileProgressText">0 / 20 (0%)</span>
        </div>
        <div class="w-full h-2 bg-slate-100 rounded-full overflow-hidden">
          <div
            id="progressBar"
            class="h-full bg-blue-600 rounded-full transition-all duration-300"
            style="width: 0%"
          ></div>
        </div>
      </div>
    </div>

    <!-- 주차별 필터 & 오답노트 탭 바 -->
    <div class="border-t border-slate-100 bg-slate-50/70">
      <div class="max-w-5xl mx-auto px-4 sm:px-6 py-2 flex items-center gap-1.5 overflow-x-auto no-scrollbar" id="filterTabs">
        <!-- JS에서 탭 버튼 동적 렌더링 -->
      </div>
    </div>
  </header>

  <!-- 메인 콘텐츠 레이아웃 (좌측 문제 영역 + 우측/상단 문항 네비게이션) -->
  <main class="max-w-5xl mx-auto px-4 sm:px-6 py-6 pb-24">

    <!-- 채점 결과 대시보드 (채점 후 표시) -->
    <section id="resultDashboard" class="hidden mb-8 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
      <div class="bg-slate-900 text-white px-6 py-5 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
        <div>
          <p class="text-xs uppercase tracking-wider text-blue-400 font-bold">EXAM RESULT SUMMARY</p>
          <h2 class="text-2xl sm:text-3xl font-extrabold mt-1" id="totalScoreTitle">0 / 20 문항 정답 (0점)</h2>
          <p class="text-sm text-slate-300 mt-1" id="totalScoreSub">주차별 정답률과 아래 해설을 확인해 보세요.</p>
        </div>
        <div class="flex flex-wrap gap-2">
          <button
            type="button"
            onclick="filterWrongOnly()"
            class="px-4 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-sm font-semibold shadow-sm transition cursor-pointer"
          >
            오답만 모아보기
          </button>
          <button
            type="button"
            onclick="retryWrongOnly()"
            class="px-4 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-600 text-slate-950 text-sm font-bold shadow-sm transition cursor-pointer"
          >
            오답만 다시 풀기
          </button>
        </div>
      </div>

      <!-- 주차별 성취도 분석 그리드 -->
      <div class="p-6">
        <h3 class="text-sm font-bold text-slate-700 mb-3">주차별 객관식 정답률 분석</h3>
        <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-6 gap-3" id="weekBreakdownGrid">
          <!-- JS에서 주차별 카드 렌더링 -->
        </div>
      </div>
    </section>

    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
      <!-- 좌측 메인 문제 목록 (8컬럼) -->
      <div class="lg:col-span-8 space-y-6" id="questionsContainer">
        <!-- 주관식 및 객관식 카드 동적 렌더링 -->
      </div>

      <!-- 우측 문항 네비게이션 사이드바 (4컬럼, 데스크톱 스티키) -->
      <aside class="lg:col-span-4 lg:sticky lg:top-36 space-y-4">
        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
          <div class="flex items-center justify-between mb-3">
            <h2 class="text-sm font-bold text-slate-900">문항 빠른 이동 (OMR 현황)</h2>
            <span class="text-xs text-slate-500" id="navStatusLegend">클릭 시 이동</span>
          </div>

          <!-- 주관식 네비게이션 -->
          <div class="mb-4">
            <div class="text-xs font-semibold text-slate-500 mb-2">주관식 서술형 (2문항)</div>
            <div class="grid grid-cols-2 gap-2" id="subNavGrid"></div>
          </div>

          <!-- 객관식 네비게이션 -->
          <div>
            <div class="text-xs font-semibold text-slate-500 mb-2">객관식 4지선다 (1~20번)</div>
            <div class="grid grid-cols-5 gap-2" id="objNavGrid"></div>
          </div>

          <!-- 범례 -->
          <div class="mt-4 pt-3 border-t border-slate-100 flex flex-wrap gap-3 text-xs text-slate-600">
            <span class="inline-flex items-center gap-1.5">
              <span class="w-2.5 h-2.5 rounded-full bg-slate-200 inline-block"></span> 미풀이
            </span>
            <span class="inline-flex items-center gap-1.5">
              <span class="w-2.5 h-2.5 rounded-full bg-blue-600 inline-block"></span> 선택됨
            </span>
            <span class="inline-flex items-center gap-1.5">
              <span class="w-2.5 h-2.5 rounded-full bg-emerald-500 inline-block"></span> 정답
            </span>
            <span class="inline-flex items-center gap-1.5">
              <span class="w-2.5 h-2.5 rounded-full bg-rose-500 inline-block"></span> 오답
            </span>
          </div>

          <button
            type="button"
            onclick="gradeQuiz()"
            class="w-full mt-5 py-3 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-bold text-sm shadow-sm transition cursor-pointer"
          >
            전체 채점 및 결과 확인
          </button>
        </div>

        <!-- 학습 팁 박스 -->
        <div class="bg-blue-50/70 border border-blue-100 rounded-2xl p-4 text-xs text-blue-900 leading-relaxed">
          <p class="font-bold mb-1">💡 시험 대비 활용 팁</p>
          <p>
            상단 탭에서 <strong>주차별(8~14주차)</strong>로 끊어서 집중 복습하거나, 채점 후 <strong>[오답만 다시 풀기]</strong>를 눌러 틀린 문항만 반복 점검할 수 있습니다.
          </p>
        </div>
      </aside>
    </div>
  </main>

  <!-- 커스텀 알림/확인 모달 (alert/confirm 대체) -->
  <div id="customModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/50 backdrop-blur-xs p-4">
    <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-xl border border-slate-200">
      <h3 class="text-base font-bold text-slate-900" id="modalTitle">알림</h3>
      <p class="text-sm text-slate-600 mt-2 leading-relaxed" id="modalMessage">내용</p>
      <div class="mt-5 flex justify-end gap-2" id="modalActions">
        <button
          type="button"
          onclick="closeModal()"
          class="px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-sm font-semibold cursor-pointer"
        >
          닫기
        </button>
      </div>
    </div>
  </div>

  <script>
    // ==========================================
    // 1. 퀴즈 데이터 정의 (8주차 ~ 14주차)
    // ==========================================
    const subjectiveData = [
      {
        id: "sub-1",
        num: "주관식 1",
        week: "8주차",
        topic: "스포츠 손상 응급처치",
        question: "급성 스포츠 손상 시 대처하는 PRICE 응급처치의 각 알파벳이 의미하는 용어와 그 핵심 내용을 서술하시오.",
        placeholder: "예) P - Protection(보호): 통증 유발 자세 및 움직임 48시간 금지, 보조기/부목 고정...",
        modelAnswer: [
          "• <strong>P - Protection(보호):</strong> 통증을 유발하는 자세와 움직임은 48시간 동안 금지하고, 손상 부위 주변을 보조기나 부목 등으로 움직이지 않게 함.",
          "• <strong>R - Rest(휴식):</strong> 손상 부위에 외부 스트레스가 가해지지 않도록 하고, 재활 프로그램 시행을 위해 48~72시간의 안정을 취함.",
          "• <strong>I - Icing(냉각 처치):</strong> 급성 손상 초기 냉각 처치를 통해 손상 범위를 제한하고 혈종 증대를 방지함.",
          "• <strong>C - Compression(압박):</strong> 냉각 처치 후 또는 동시에 탄력 붕대 등을 이용해 압박하여 냉각 치료 효과를 높임.",
          "• <strong>E - Elevation(거상):</strong> 손상 부위를 심장보다 높게 들어 올려 부종을 감소시킴."
        ].join("<br>")
      },
      {
        id: "sub-2",
        num: "주관식 2",
        week: "11주차",
        topic: "척수손상 합병증",
        question: "흉추 T6 이상의 척수손상 환자에게서 손상된 척수 아래 부위의 유해자극에 대한 대량의 교감신경 반응으로 발생하는 급성 임상 증후군의 명칭과 주요 증상 3가지, 예방법 1가지를 서술하시오.",
        placeholder: "예) 명칭: 자율신경반사이상 / 증상: 혈압 상승, 두통, 심박수 감소 / 예방법: 운동 전 방광과 장 비우기",
        modelAnswer: [
          "• <strong>명칭:</strong> 자율신경반사이상 (Autonomic Dysreflexia, AD)",
          "• <strong>주요 증상:</strong> 혈압 상승, 두통, 심박수 감소, 땀 분비 증가, 배뇨·배변 기능 이상 느낌 등 (중 3가지)",
          "• <strong>예방법:</strong> 운동 전 방광과 장을 비움 (또는 운동 전 장·방광·혈압 점검, 이상 심할 시 운동 중단)"
        ].join("<br>")
      }
    ];

    const objectiveData = [
      {
        id: 1,
        week: "8주차",
        topic: "운동발달의 원리",
        question: "1. 운동발달의 원리에 대한 설명으로 옳지 않은 것은?",
        options: [
          "순서와 방향성은 머리에서 다리, 중심에서 말초, 전체운동에서 특수운동 방향으로 진행된다.",
          "분화와 통합은 전체 반응이 특수반응으로 분화되는 동시에 여러 반응이 통합되어 새로운 체제를 형성하는 과정이다.",
          "항상성이란 환경 변화와 무관하게 형태적·생리적 상태를 끊임없이 변화시키려는 성질을 말한다.",
          "상호작용성은 개인의 발달이 유전과 환경의 상호작용으로 일어난다는 원리이다."
        ],
        answer: 2,
        explanation: "항상성은 환경 변화에도 형태적·생리적 상태를 안정된 범위로 유지하려는 성질입니다."
      },
      {
        id: 2,
        week: "8주차",
        topic: "갤러휴 운동발달 단계",
        question: "2. 갤러휴(Gallahue)의 운동발달 단계에 대한 설명으로 옳은 것은?",
        options: [
          "반사 운동단계의 정보 유입단계(태아~4개월)에서는 의도적 반응을 보이기 시작한다.",
          "기초 운동단계의 반사 억제단계(출생~1세)에서는 반사가 줄어들고 움직임을 스스로 조절하려 한다.",
          "기본 운동단계의 초기단계(2~3세)에서는 동작이 안정적이고 리듬감 있게 발전한다.",
          "전문화 운동단계의 전이단계(7~10세)에서는 운동기술을 응용해 자신만의 스타일을 형성한다."
        ],
        answer: 1,
        explanation: "정보 유입단계는 자극에 반응하는 시기, 초기단계(2~3세)는 기초 동작을 서툴게 시도하는 시기, 전이단계(7~10세)는 규칙 있는 놀이나 스포츠를 시작하는 시기입니다."
      },
      {
        id: 3,
        week: "8주차",
        topic: "ACSM 건강검진",
        question: "3. ACSM의 운동 시작 전 건강검진 및 개인 진단법에 대한 설명으로 옳은 것은?",
        options: [
          "운동 시작 전 건강검진은 운동 적합성을 파악하기 위한 활동이다.",
          "ACSM은 2022년부터 개인 진단표를 'PAR-Q'로 전면 변경하였다.",
          "PAR-Q+ 문항에는 최근 12개월 이내에 의식을 잃은 적이 있는지 묻는 항목이 없다.",
          "운동 시작 전 건강검진은 희망 운동 강도와 무관하게 시행한다."
        ],
        answer: 0,
        explanation: "ACSM은 2022년부터 ‘2022 PAR-Q+’로 변경하였으며, 12개월 이내 의식 소실 문항이 포함되고 희망 운동 강도 역시 주요 확인 요소입니다."
      },
      {
        id: 4,
        week: "8주차",
        topic: "PRICE 응급처치",
        question: "4. 스포츠 손상에 대한 PRICE 응급처치 방법으로 옳지 않은 것은?",
        options: [
          "Protection(보호): 통증을 유발하는 자세와 움직임은 48시간 동안 금지하고 보조기나 부목 등을 활용한다.",
          "Rest(휴식): 외부 스트레스가 가해지지 않도록 하고 48~72시간의 안정을 취한다.",
          "Icing(냉각 처치): 급성 손상 초기 냉각 처치는 손상 범위를 제한하고 혈종 증대를 방지한다.",
          "Elevation(거상): 손상 부위를 심장보다 낮게 위치시켜 부종을 감소시킨다."
        ],
        answer: 3,
        explanation: "거상(Elevation)은 손상 부위를 심장보다 '높게' 들어 올려 부종을 감소시키는 방법입니다."
      },
      {
        id: 5,
        week: "9주차",
        topic: "지적장애 인지특성",
        question: "5. 지적장애인의 인지적 특성과 그에 따른 스포츠지도 방법으로 옳지 않은 것은?",
        options: [
          "어휘가 한정되어 있고 간단한 단어를 사용하므로 간단하고 명료한 단어로 지도한다.",
          "단기 기억력이 좋지 않으므로 규칙을 단순화하고 반복 학습을 시행한다.",
          "학습한 운동기술의 일반화 수준이 낮으므로 다양한 환경에서 경험하게 한다.",
          "주의 집중 시간이 길고 과제 수행이 빠르므로 언어적 설명 위주로 길게 지도한다."
        ],
        answer: 3,
        explanation: "지적장애인은 주의 집중 시간이 매우 짧고 어휘가 한정되어 있으므로 시범과 간단·명료한 언어 지도를 병행해야 합니다."
      },
      {
        id: 6,
        week: "9주차",
        topic: "다운증후군 특성",
        question: "6. 다운증후군 장애인의 신체적 특성으로 옳지 않은 것은?",
        options: [
          "목뼈(1, 2번 경추) 사이가 많이 흔들리는 환축추 불안정이 나타날 수 있다.",
          "새가슴이나 내반족(발바닥이 안쪽을 향해 굳은 상태)이 나타날 수 있다.",
          "척추가 휘어 있거나 고관절 탈구가 발생할 수 있으며, 고관절 과신전 부상에 주의해야 한다.",
          "근육 기능이 항진되어 앉거나 서는 동작이 매우 빠르고 관절 가동범위가 180도 이하로 제한된다."
        ],
        answer: 3,
        explanation: "다운증후군은 근육 기능 저하로 앉거나 서는 행동이 어렵고, 관절 각도가 180도를 넘는 과신전 부상에 주의해야 합니다."
      },
      {
        id: 7,
        week: "9주차",
        topic: "지적장애 지도전략",
        question: "7. 지적장애인의 스포츠지도전략으로 가장 적절한 것은?",
        options: [
          "주의 집중 시간이 짧으므로 주변 환경을 산만하게 구성해 흥미를 유발한다.",
          "한 번에 여러 가지 복잡한 기술을 동시에 지도하여 학습 시간을 단축한다.",
          "음악, 무용, 리듬 등의 활동을 동기유발 매개로 활용하고, 기술적 발전 시 많은 칭찬을 제공한다.",
          "중도 및 최중도 지적장애인에게는 부상 위험과 무관하게 과격한 신체활동을 적극 권장한다."
        ],
        answer: 2,
        explanation: "주변 환경이 산만해지지 않게 하고 한 번에 한 가지 기술만 지도하며, 중도·최중도는 부상 위험이 높으므로 과격한 신체활동을 삼갑니다."
      },
      {
        id: 8,
        week: "10주차",
        topic: "자폐성 장애 이해",
        question: "8. 자폐성 장애의 이해 및 특성에 대한 설명으로 옳지 않은 것은?",
        options: [
          "내면 세계에 칩거 또는 집착하여 외부 환경에 무관심한 증상을 나타낼 수 있다.",
          "호명반응이 없거나 눈을 맞추지 않으며, 특정 행동이나 동작을 반복하는 상동행동이 나타날 수 있다.",
          "변화에 대한 거부감과 감각자극에 대한 특별한 반응을 보이며, 자해 행위나 공격 성향이 나타날 수 있다.",
          "3세 이전에는 언어표현과 이해, 사람들과의 놀이에 과도하게 집착하는 현상을 보인다."
        ],
        answer: 3,
        explanation: "3세 이전부터 언어표현과 이해, 사람들과의 놀이에 관심이 없거나 저조한 현상을 보입니다."
      },
      {
        id: 9,
        week: "10주차",
        topic: "자폐성 장애 지도전략",
        question: "9. 자폐성 장애인의 스포츠 지도전략으로 적절한 것은?",
        options: [
          "의사소통의 어려움을 고려하여 그림 카드 등 시각적 단서를 제공하고 언어적·비언어적 지도를 병행한다.",
          "예측 불가능성을 높이기 위해 신체활동 순서와 절차를 매번 무작위로 바꾼다.",
          "지도 환경을 비구조화하고 주변의 불필요한 감각 자극을 늘린다.",
          "환경적 단서보다 길고 추상적인 언어적 단서만을 사용한다."
        ],
        answer: 0,
        explanation: "자폐성 장애인은 환경을 구조화하고 일관성을 유지하며, 그림 카드 등 시각적·환경적 단서를 활용하는 것이 효과적입니다."
      },
      {
        id: 10,
        week: "10주차",
        topic: "ADHD 특성",
        question: "10. 주의력 결핍·과잉행동 장애(ADHD)의 주요 특성으로 옳지 않은 것은?",
        options: [
          "주의집중이 어렵거나 과잉행동, 충동성 행동이 자주 나타난다.",
          "일을 성급하게 충동적으로 결정하고 사소한 일로 다투거나 허락 없이 자리를 이탈할 수 있다.",
          "정확한 운동 조절과 적절한 시간적 행동(타이밍)이 서툴 수 있다.",
          "증상은 12세 이후에 처음으로 출현하며, 뇌 전두엽 이상은 나타나지 않는다."
        ],
        answer: 3,
        explanation: "ADHD 증상은 12세 이전에 출현하며, 뇌의 전두엽 이상으로 억제력·기억력 등에 어려움을 동반합니다."
      },
      {
        id: 11,
        week: "11주차",
        topic: "지체장애 유형",
        question: "11. 지체장애인의 유형별 구분 및 특성에 대한 설명으로 옳은 것은?",
        options: [
          "절단장애에서 느끼는 환상 통증(상상 통증)은 절단 부위가 남아 있는 것처럼 느끼며 통증을 겪는 현상이다.",
          "다발성 경화증은 폴리오바이러스 감염으로 척수 운동세포에 영향을 미쳐 뼈 변형을 일으키는 질환이다.",
          "근이영양증은 손상이 진행적이지 않으며 관절이 완전히 고정되는 완전 강직만을 의미한다.",
          "척추 측만증은 만곡 각도가 10도 이상일 때 변형 등의 장애에 해당한다."
        ],
        answer: 0,
        explanation: "폴리오바이러스 감염은 회백수염(소아마비)이며, 근이영양증은 근육 퇴화가 진행되는 유전성 질환이고, 척추 측만증 기준은 만곡 각도 40도 이상입니다."
      },
      {
        id: 12,
        week: "11주차",
        topic: "지체장애 지도 유의사항",
        question: "12. 지체장애인의 스포츠지도 시 유의사항으로 옳지 않은 것은?",
        options: [
          "양팔과 양다리의 균형적 발달을 돕고, 한쪽 지체장애인은 반대편 근육 강화를 고려한다.",
          "비만 예방을 위해 규칙적 운동이 필요하며, 근·근지구력이 약할 때는 선수교체 등으로 휴식을 제공한다.",
          "기립성 저혈압 증상이 있는 경우 서 있는 상태가 오래가지 않도록 유의한다.",
          "욕창 예방을 위해 운동 후 휠체어 좌석에서 엉덩이를 들어 올리는 동작은 피해야 한다."
        ],
        answer: 3,
        explanation: "욕창 예방을 위해서는 운동 후 휠체어 좌석에서 엉덩이를 들어 올려 피부 압박을 감소시켜야 합니다."
      },
      {
        id: 13,
        week: "11주차",
        topic: "척수장애 기능수준",
        question: "13. 척수장애의 개념과 손상 수준에 따른 기능 수준에 대한 설명으로 옳은 것은?",
        options: [
          "척수장애는 지체장애와 판정 기준이 같으므로 별도로 구분하지 않는다.",
          "3경추(C-3) 이상의 척추 신경 상해는 사망에 이를 수 있으며, 위쪽 손상일수록 장애 정도가 심각하다.",
          "2흉추(T-2) 이상 상해 시 하지마비, 2흉추(T-2) 이하 상해 시 사지마비가 초래된다.",
          "척수장애인은 근육량이 많아 일반인보다 산소소비량이 현저히 많다."
        ],
        answer: 1,
        explanation: "척수장애는 별도 기준으로 구분되며, 2흉추 이상은 사지마비·2흉추 이하는 하지마비이고, 근육 감소로 산소소비량이 적습니다."
      },
      {
        id: 14,
        week: "11주차",
        topic: "자율신경반사이상",
        question: "14. 자율신경반사이상(AD)에 대한 설명으로 옳지 않은 것은?",
        options: [
          "흉추 T6 이상의 척수손상 환자에게서 발생 가능성이 높다.",
          "혈압 상승, 두통, 심박수 감소, 땀 분비 증가 등의 증상이 나타날 수 있다.",
          "예방을 위해 운동 전 방광과 장을 비우고, 자율신경 이상이 심할 시 운동을 중단한다.",
          "예방이 불가능하므로 운동 전 방광이나 장 상태는 점검하지 않는다."
        ],
        answer: 3,
        explanation: "자율신경반사이상은 운동 전 방광과 장을 비우고 점검하는 방식으로 예방할 수 있습니다."
      },
      {
        id: 15,
        week: "12주차",
        topic: "청각장애 유형",
        question: "15. 청각장애의 특성과 유형에 대한 설명으로 옳은 것은?",
        options: [
          "전음성 장애는 소리를 외이에서 내이로 전달하는 과정의 난청으로, 소리 왜곡 없이 희미하게 들릴 수 있다.",
          "감음신경성 장애는 고주파수 대역보다 저주파수 대역의 청력 손실이 훨씬 크다.",
          "청각장애는 신체 발달과 운동 기능에 항상 치명적인 저하를 초래한다.",
          "인공와우 이식 후에는 정전기 발생 위험과 무관하게 레슬링이나 유도 등 과격한 신체활동을 권장한다."
        ],
        answer: 0,
        explanation: "감음신경성 장애는 고주파수 대역 손실이 크며, 청각장애가 신체 발달에 미치는 영향은 적고, 인공와우 이식 후 과격한 신체활동은 삼가야 합니다."
      },
      {
        id: 16,
        week: "12주차",
        topic: "청각장애 지도법",
        question: "16. 청각장애인의 스포츠지도 방법으로 옳지 않은 것은?",
        options: [
          "손들기, 발 구르기, 전등, 깃발 등을 활용해 주의를 집중시키고 시각적 단서와 시범을 활용한다.",
          "주요 지시 사항은 운동 시작 전에 전달하거나 동료를 통해 이해시키고, 활동 중인 사람에게 지시하는 것은 삼간다.",
          "통역을 사용할 때는 시선을 통역사가 아닌 청각장애인에게 맞추며, 필요시 필기도구를 활용한다.",
          "청각장애인의 스포츠지도 시에는 반드시 스포츠 용기구를 특수 변형해야 한다."
        ],
        answer: 3,
        explanation: "청각장애인 스포츠지도 시 스포츠 용기구의 변형은 필요하지 않습니다."
      },
      {
        id: 17,
        week: "14주차",
        topic: "시각장애 원인",
        question: "17. 시각장애의 발생 원인과 주요 증상에 대한 연결로 옳지 않은 것은?",
        options: [
          "백색증: 멜라닌 색소 부족 선천성 질환으로 시력 저하, 눈부심, 안구진탕, 사시 등이 나타날 수 있다.",
          "녹내장: 안압 상승 등으로 시신경이 손상되어 시야가 점차 좁아지며 두통·눈 통증·구토가 발생할 수 있다.",
          "황반변성: 망막 중심부인 황반이 손상되어 중심 시력이 저하되며 사물이 찌그러지거나 중심부가 흐리게 보인다.",
          "망막색소변성: 눈 자체 손상 없이 뇌의 시각정보 처리 기능에만 문제가 생겨 사물의 위치를 파악하지 못하는 질환이다."
        ],
        answer: 3,
        explanation: "뇌의 시각정보 처리 기능 문제는 대뇌피질성 시각장애이며, 망막색소변성은 망막의 빛 감지 세포 손상으로 야맹증과 터널시야가 나타납니다."
      },
      {
        id: 18,
        week: "14주차",
        topic: "시각장애 등급분류",
        question: "18. 시각장애인의 스포츠활동 등급분류(B1, B2, B3)에 대한 설명으로 옳은 것은?",
        options: [
          "B1은 빛을 전혀 감지하지 못하거나 감지하더라도 방향을 알지 못하고 짧은 거리의 손 형태를 감지할 수 없는 경우이다.",
          "B2는 시력 2/60m~6/60m, 시야 5도 이상 20도 이하인 경우이다.",
          "B3는 손의 상태를 인지할 수 있는 단계에서부터 시야 5도 이하인 경우이다.",
          "B1에서 B3로 갈수록 시각장애 정도가 더 심해진다."
        ],
        answer: 0,
        explanation: "B2는 손 상태 인지 단계~2/60m 또는 시야 5도 이하, B3는 시력 2/60m~6/60m 또는 시야 5도 이상 20도 이하이며 B1이 가장 중증입니다."
      },
      {
        id: 19,
        week: "14주차",
        topic: "시각장애 경기종목",
        question: "19. 시각장애인 경기종목의 특성과 경기방법에 대한 설명으로 옳지 않은 것은?",
        options: [
          "육상 트랙에서 T11 선수는 가이드러너와 연결끈을 잡고 함께 달릴 수 있다.",
          "축구의 B1 경기(5인제 축구)에서는 방울 소리 등 방향정위를 활용하고, B2·B3 경기는 저시력 풋살 규칙을 적용한다.",
          "볼링에서는 투구 방향과 신체 위치를 파악하기 위해 핸드 가이드 레일을 활용할 수 있다.",
          "탠덤 사이클(2인용 자전거)에서는 시각장애인이 앞자리에 앉아 방향 조정을 주도하고 비장애인이 뒷자리에 앉는다."
        ],
        answer: 3,
        explanation: "탠덤 사이클에서는 비장애인이 앞자리, 시각장애인이 뒷자리에 앉습니다."
      },
      {
        id: 20,
        week: "14주차",
        topic: "시각장애 지도 유의사항",
        question: "20. 시각장애인 스포츠지도 시 유의사항으로 옳지 않은 것은?",
        options: [
          "사용 용기구는 바닥, 천장, 벽면 등 주변 색깔과 구분되도록 대비를 준다.",
          "경기 전에 경기장과 장비의 모양·크기·재질 등을 미리 파악할 수 있도록 한다.",
          "신체적 가이던스(physical guidance)의 강도는 점진적으로 줄이고, 청각·촉각 활용과 브레일(braille) 방법을 활용할 수 있다.",
          "독립성을 기르기 위해 청각 및 촉각을 사용하지 않도록 습관화하며, 운동 경계선이나 장비에 음향 신호를 사용하는 것을 피한다."
        ],
        answer: 3,
        explanation: "독립성을 기르기 위해 청각 및 촉각의 활용을 습관화하고, 방향정위를 위해 목소리·나무 방울·자동 방향 감지기 등을 사용합니다."
      }
    ];

    const symbols = ["①", "②", "③", "④"];

    // ==========================================
    // 2. 애플리케이션 상태 관리
    // ==========================================
    const state = {
      currentTab: "ALL", // ALL, SUB, 8주차, 9주차, 10주차, 11주차, 12주차, 14주차, WRONG
      subAnswers: { "sub-1": "", "sub-2": "" },
      subChecked: { "sub-1": false, "sub-2": false },
      subSelfScore: { "sub-1": null, "sub-2": null }, // true(정답인정) | false(보완필요) | null
      objAnswers: {}, // { 1: 2, ... }
      isGraded: false
    };

    const tabs = [
      { key: "ALL", label: "전체 문항 (22)" },
      { key: "SUB", label: "주관식 (2)" },
      { key: "8주차", label: "8주차 · 운동발달/PRICE" },
      { key: "9주차", label: "9주차 · 지적장애" },
      { key: "10주차", label: "10주차 · 정서행동장애" },
      { key: "11주차", label: "11주차 · 지체·척수장애" },
      { key: "12주차", label: "12주차 · 청각장애" },
      { key: "14주차", label: "14주차 · 시각장애" },
      { key: "WRONG", label: "오답노트" }
    ];

    // ==========================================
    // 3. 초기 렌더링 및 UI 업데이트
    // ==========================================
    function init() {
      renderTabs();
      renderQuestions();
      renderNavGrids();
      updateProgress();
    }

    function renderTabs() {
      const container = document.getElementById("filterTabs");
      const wrongCount = getWrongQuestionIds().length;

      container.innerHTML = tabs.map(tab => {
        const isActive = state.currentTab === tab.key;
        let label = tab.label;
        if (tab.key === "WRONG") {
          label = `오답노트${state.isGraded ? ` (${wrongCount})` : ""}`;
        }

        const baseClass = "px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap transition cursor-pointer";
        const activeClass = tab.key === "WRONG"
          ? "bg-rose-600 text-white shadow-xs"
          : "bg-blue-600 text-white shadow-xs";
        const inactiveClass = "bg-white text-slate-600 hover:bg-slate-200/70 border border-slate-200";

        return `
          <button
            type="button"
            onclick="setTab('${tab.key}')"
            class="${baseClass} ${isActive ? activeClass : inactiveClass}"
          >
            ${label}
          </button>
        `;
      }).join("");
    }

    function setTab(tabKey) {
      if (tabKey === "WRONG" && !state.isGraded) {
        showAlert("오답노트 안내", "먼저 문제를 풀고 상단 또는 우측의 [채점하기] 버튼을 눌러 채점을 완료해 주세요.");
        return;
      }
      state.currentTab = tabKey;
      renderTabs();
      renderQuestions();
    }

    function getWrongQuestionIds() {
      if (!state.isGraded) return [];
      return objectiveData
        .filter(q => state.objAnswers[q.id] !== q.answer)
        .map(q => q.id);
    }

    function renderQuestions() {
      const container = document.getElementById("questionsContainer");
      let html = "";

      // 주관식 표시 조건
      const showSub = state.currentTab === "ALL" || state.currentTab === "SUB";
      if (showSub) {
        html += `
          <div class="flex items-center justify-between pt-1">
            <h2 class="text-base font-extrabold text-slate-900 flex items-center gap-2">
              <span class="w-1.5 h-5 bg-blue-600 rounded-full inline-block"></span>
              주관식 서술형 (2문항)
            </h2>
            <span class="text-xs text-slate-500">작성 후 모범답안 비교</span>
          </div>
        `;

        subjectiveData.forEach(sq => {
          const userVal = state.subAnswers[sq.id] || "";
          const showAns = state.subChecked[sq.id] || state.isGraded;
          const selfMark = state.subSelfScore[sq.id];

          html += `
            <article id="card-${sq.id}" class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-xs transition">
              <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                <div class="flex items-center gap-2">
                  <span class="px-2.5 py-0.5 rounded-md text-xs font-bold bg-indigo-50 text-indigo-700">${sq.num}</span>
                  <span class="px-2.5 py-0.5 rounded-md text-xs font-semibold bg-slate-100 text-slate-600">${sq.week} · ${sq.topic}</span>
                </div>
                ${selfMark === true ? '<span class="text-xs font-bold text-emerald-600 bg-emerald-50 px-2.5 py-0.5 rounded-full">✓ 자가 채점: 정답</span>' : ''}
                ${selfMark === false ? '<span class="text-xs font-bold text-amber-600 bg-amber-50 px-2.5 py-0.5 rounded-full">! 자가 채점: 복습 필요</span>' : ''}
              </div>

              <h3 class="text-base font-bold text-slate-900 leading-snug mb-3">${sq.question}</h3>

              <textarea
                rows="3"
                placeholder="${sq.placeholder}"
                oninput="handleSubInput('${sq.id}', this.value)"
                class="w-full rounded-xl border border-slate-200 focus:border-blue-500 focus:ring-2 focus:ring-blue-100 p-3.5 text-sm text-slate-800 outline-none transition resize-y"
              >${escapeHtml(userVal)}</textarea>

              <div class="mt-3 flex flex-wrap items-center justify-between gap-2">
                <button
                  type="button"
                  onclick="toggleSubAnswer('${sq.id}')"
                  class="px-3.5 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-white text-xs font-semibold transition cursor-pointer"
                >
                  ${showAns ? "모범답안 숨기기" : "모범답안 확인"}
                </button>

                <div class="flex items-center gap-1.5 text-xs">
                  <span class="text-slate-500 mr-1">자가 체크:</span>
                  <button
                    type="button"
                    onclick="markSubSelf('${sq.id}', true)"
                    class="px-2.5 py-1 rounded-lg border text-xs font-semibold transition cursor-pointer ${selfMark === true ? 'bg-emerald-600 text-white border-emerald-600' : 'bg-white text-slate-600 border-slate-200 hover:bg-emerald-50'}"
                  >
                    완벽함
                  </button>
                  <button
                    type="button"
                    onclick="markSubSelf('${sq.id}', false)"
                    class="px-2.5 py-1 rounded-lg border text-xs font-semibold transition cursor-pointer ${selfMark === false ? 'bg-amber-500 text-white border-amber-500' : 'bg-white text-slate-600 border-slate-200 hover:bg-amber-50'}"
                  >
                    보완 필요
                  </button>
                </div>
              </div>

              ${showAns ? `
                <div class="mt-4 p-4 rounded-xl bg-slate-50 border-l-4 border-indigo-600 text-sm text-slate-700 leading-relaxed">
                  <div class="font-bold text-indigo-900 mb-1.5">[모범답안]</div>
                  ${sq.modelAnswer}
                </div>
              ` : ""}
            </article>
          `;
        });
      }

      // 객관식 필터링
      let filteredObj = [];
      if (state.currentTab === "ALL") {
        filteredObj = objectiveData;
      } else if (state.currentTab === "WRONG") {
        filteredObj = objectiveData.filter(q => state.objAnswers[q.id] !== q.answer);
      } else if (state.currentTab !== "SUB") {
        filteredObj = objectiveData.filter(q => q.week === state.currentTab);
      }

      if (state.currentTab === "WRONG" && filteredObj.length === 0) {
        html += `
          <div class="bg-emerald-50 border border-emerald-200 rounded-2xl p-8 text-center">
            <div class="text-3xl mb-2">🎉</div>
            <h3 class="text-lg font-extrabold text-emerald-900">틀린 문제가 없습니다!</h3>
            <p class="text-sm text-emerald-700 mt-1">모든 객관식 문항을 정확히 맞추셨습니다.</p>
            <button
              type="button"
              onclick="setTab('ALL')"
              class="mt-4 px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-semibold cursor-pointer"
            >
              전체 문항으로 돌아가기
            </button>
          </div>
        `;
      } else if (filteredObj.length > 0) {
        html += `
          <div class="flex items-center justify-between pt-2">
            <h2 class="text-base font-extrabold text-slate-900 flex items-center gap-2">
              <span class="w-1.5 h-5 bg-blue-600 rounded-full inline-block"></span>
              객관식 4지선다 (${filteredObj.length}문항)
            </h2>
            <span class="text-xs text-slate-500">정답 선택 시 자동 저장</span>
          </div>
        `;

        filteredObj.forEach(q => {
          const selected = state.objAnswers[q.id];
          const isCorrect = state.isGraded && selected === q.answer;
          const isWrong = state.isGraded && selected !== q.answer;

          let cardBorder = "border-slate-200 bg-white";
          if (isCorrect) cardBorder = "border-emerald-400 bg-emerald-50/30";
          if (isWrong) cardBorder = "border-rose-400 bg-rose-50/30";

          html += `
            <article id="card-obj-${q.id}" class="rounded-2xl border-2 ${cardBorder} p-5 sm:p-6 shadow-xs transition">
              <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                <span class="px-2.5 py-0.5 rounded-md text-xs font-bold bg-blue-50 text-blue-700">
                  ${q.week} · ${q.topic}
                </span>
                ${isCorrect ? '<span class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-emerald-100 text-emerald-800">✓ 정답</span>' : ''}
                ${isWrong ? `<span class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-rose-100 text-rose-800">✕ ${selected === undefined ? '미선택 오답' : '오답'}</span>` : ''}
              </div>

              <h3 class="text-base font-bold text-slate-900 leading-snug mb-4">${q.question}</h3>

              <div class="space-y-2.5">
                ${q.options.map((opt, idx) => {
                  const isChosen = selected === idx;
                  const isAnswerOpt = q.answer === idx;

                  let optStyle = "border-slate-200 bg-white hover:border-blue-400 hover:bg-slate-50 text-slate-700";
                  if (!state.isGraded && isChosen) {
                    optStyle = "border-blue-600 bg-blue-50/80 text-blue-950 font-semibold ring-1 ring-blue-600";
                  } else if (state.isGraded) {
                    if (isAnswerOpt) {
                      optStyle = "border-emerald-600 bg-emerald-100/80 text-emerald-950 font-bold";
                    } else if (isChosen && !isAnswerOpt) {
                      optStyle = "border-rose-500 bg-rose-100/80 text-rose-950 line-through decoration-rose-500";
                    } else {
                      optStyle = "border-slate-200 bg-white/70 text-slate-500";
                    }
                  }

                  return `
                    <button
                      type="button"
                      onclick="selectObjective(${q.id}, ${idx})"
                      class="w-full text-left p-3.5 rounded-xl border ${optStyle} flex items-start gap-3 transition cursor-pointer"
                    >
                      <span class="shrink-0 w-6 h-6 rounded-full flex items-center justify-center text-xs font-bold ${
                        state.isGraded && isAnswerOpt
                          ? 'bg-emerald-600 text-white'
                          : isChosen
                          ? 'bg-blue-600 text-white'
                          : 'bg-slate-100 text-slate-600'
                      }">
                        ${symbols[idx]}
                      </span>
                      <span class="text-sm leading-relaxed pt-0.5">${opt}</span>
                    </button>
                  `;
                }).join("")}
              </div>

              ${state.isGraded ? `
                <div class="mt-4 p-4 rounded-xl bg-white border border-slate-200 border-l-4 ${isCorrect ? 'border-l-emerald-600' : 'border-l-rose-600'} text-sm text-slate-700 leading-relaxed">
                  <div class="font-bold ${isCorrect ? 'text-emerald-800' : 'text-rose-800'} mb-1">
                    정답: ${symbols[q.answer]}번
                  </div>
                  <p>${q.explanation}</p>
                </div>
              ` : ""}
            </article>
          `;
        });
      }

      container.innerHTML = html;
    }

    function renderNavGrids() {
      // 주관식 네비게이션
      const subNav = document.getElementById("subNavGrid");
      subNav.innerHTML = subjectiveData.map(sq => {
        const hasText = (state.subAnswers[sq.id] || "").trim().length > 0;
        const selfMark = state.subSelfScore[sq.id];
        let btnClass = "bg-slate-100 text-slate-700 hover:bg-slate-200";
        if (selfMark === true) btnClass = "bg-emerald-500 text-white";
        else if (selfMark === false) btnClass = "bg-amber-500 text-white";
        else if (hasText) btnClass = "bg-blue-600 text-white";

        return `
          <button
            type="button"
            onclick="jumpToQuestion('SUB', 'card-${sq.id}')"
            class="py-2 px-2.5 rounded-lg text-xs font-bold transition cursor-pointer ${btnClass}"
          >
            ${sq.num}
          </button>
        `;
      }).join("");

      // 객관식 네비게이션 (1~20)
      const objNav = document.getElementById("objNavGrid");
      objNav.innerHTML = objectiveData.map(q => {
        const selected = state.objAnswers[q.id];
        let btnClass = "bg-slate-100 text-slate-700 hover:bg-slate-200";

        if (state.isGraded) {
          btnClass = selected === q.answer
            ? "bg-emerald-500 text-white"
            : "bg-rose-500 text-white";
        } else if (selected !== undefined) {
          btnClass = "bg-blue-600 text-white";
        }

        return `
          <button
            type="button"
            onclick="jumpToQuestion('${q.week}', 'card-obj-${q.id}')"
            class="h-9 rounded-lg text-xs font-bold transition cursor-pointer ${btnClass}"
          >
            ${q.id}
          </button>
        `;
      }).join("");
    }

    function jumpToQuestion(weekKey, elementId) {
      // 현재 탭에서 해당 문항이 안 보이면 전체 탭으로 전환 후 스크롤
      const targetEl = document.getElementById(elementId);
      if (!targetEl) {
        state.currentTab = "ALL";
        renderTabs();
        renderQuestions();
      }
      setTimeout(() => {
        const el = document.getElementById(elementId);
        if (el) {
          const yOffset = -135;
          const y = el.getBoundingClientRect().top + window.pageYOffset + yOffset;
          window.scrollTo({ top: y, behavior: "smooth" });
        }
      }, 40);
    }

    // ==========================================
    // 4. 사용자 인터랙션 핸들러
    // ==========================================
    function selectObjective(qId, optIdx) {
      if (state.isGraded) return; // 채점 후에는 보기 고정 (다시 풀기 시 해제)
      state.objAnswers[qId] = optIdx;
      renderQuestions();
      renderNavGrids();
      updateProgress();
    }

    function handleSubInput(subId, value) {
      state.subAnswers[subId] = value;
      renderNavGrids();
    }

    function toggleSubAnswer(subId) {
      state.subChecked[subId] = !state.subChecked[subId];
      renderQuestions();
    }

    function markSubSelf(subId, isGood) {
      state.subSelfScore[subId] = isGood;
      renderQuestions();
      renderNavGrids();
    }

    function updateProgress() {
      const answeredCount = Object.keys(state.objAnswers).length;
      const total = objectiveData.length;
      const pct = Math.round((answeredCount / total) * 100);

      document.getElementById("headerProgressText").textContent = `${answeredCount} / ${total} 문항 (${pct}%)`;
      document.getElementById("mobileProgressText").textContent = `${answeredCount} / ${total} (${pct}%)`;
      document.getElementById("progressBar").style.width = `${pct}%`;
    }

    // ==========================================
    // 5. 채점 및 주차별 분석 / 오답 다시 풀기
    // ==========================================
    function gradeQuiz() {
      state.isGraded = true;
      state.currentTab = "ALL";

      let correctCount = 0;
      const weekStats = {};

      objectiveData.forEach(q => {
        if (!weekStats[q.week]) {
          weekStats[q.week] = { total: 0, correct: 0 };
        }
        weekStats[q.week].total += 1;

        if (state.objAnswers[q.id] === q.answer) {
          correctCount += 1;
          weekStats[q.week].correct += 1;
        }
      });

      const score100 = correctCount * 5;
      document.getElementById("totalScoreTitle").textContent = `${correctCount} / ${objectiveData.length} 문항 정답 (${score100}점)`;

      const wrongCount = objectiveData.length - correctCount;
      document.getElementById("totalScoreSub").textContent = wrongCount === 0
        ? "완벽합니다! 모든 객관식 문항을 정확히 맞추셨습니다."
        : `틀린 문항 ${wrongCount}개가 있습니다. 아래 해설을 확인하고 [오답만 다시 풀기]로 복습해 보세요.`;

      // 주차별 정답률 카드 생성
      const breakdownGrid = document.getElementById("weekBreakdownGrid");
      breakdownGrid.innerHTML = Object.entries(weekStats).map(([week, stat]) => {
        const rate = Math.round((stat.correct / stat.total) * 100);
        const badgeColor = rate === 100
          ? "text-emerald-600"
          : rate >= 50
          ? "text-blue-600"
          : "text-rose-600";

        return `
          <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 text-center">
            <div class="text-xs font-bold text-slate-500">${week}</div>
            <div class="text-lg font-extrabold ${badgeColor} mt-0.5">${stat.correct} / ${stat.total}</div>
            <div class="text-xs text-slate-400">${rate}%</div>
          </div>
        `;
      }).join("");

      document.getElementById("resultDashboard").classList.remove("hidden");

      renderTabs();
      renderQuestions();
      renderNavGrids();
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function filterWrongOnly() {
      setTab("WRONG");
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function retryWrongOnly() {
      const wrongIds = getWrongQuestionIds();
      if (wrongIds.length === 0) {
        showAlert("복습 완료", "틀린 문제가 없어 모든 문항이 정답 상태입니다!");
        return;
      }

      // 틀린 문항의 선택 기록만 초기화하고 채점 상태 해제
      wrongIds.forEach(id => {
        delete state.objAnswers[id];
      });
      state.isGraded = false;
      state.currentTab = "ALL";
      document.getElementById("resultDashboard").classList.add("hidden");

      renderTabs();
      renderQuestions();
      renderNavGrids();
      updateProgress();

      // 첫 번째 오답 문항으로 스크롤
      jumpToQuestion("ALL", `card-obj-${wrongIds[0]}`);
    }

    function resetAllQuiz() {
      state.currentTab = "ALL";
      state.subAnswers = { "sub-1": "", "sub-2": "" };
      state.subChecked = { "sub-1": false, "sub-2": false };
      state.subSelfScore = { "sub-1": null, "sub-2": null };
      state.objAnswers = {};
      state.isGraded = false;

      document.getElementById("resultDashboard").classList.add("hidden");
      closeModal();
      renderTabs();
      renderQuestions();
      renderNavGrids();
      updateProgress();
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    // ==========================================
    // 6. 커스텀 모달 유틸리티 (alert/confirm 대체)
    // ==========================================
    function showAlert(title, message) {
      document.getElementById("modalTitle").textContent = title;
      document.getElementById("modalMessage").textContent = message;
      document.getElementById("modalActions").innerHTML = `
        <button
          type="button"
          onclick="closeModal()"
          class="px-4 py-2 rounded-xl bg-blue-600 hover:bg-blue-700 text-white text-sm font-semibold cursor-pointer"
        >
          확인
        </button>
      `;
      const modal = document.getElementById("customModal");
      modal.classList.remove("hidden");
      modal.classList.add("flex");
    }

    function openConfirmModal() {
      document.getElementById("modalTitle").textContent = "퀴즈 초기화";
      document.getElementById("modalMessage").textContent = "작성한 주관식 답안과 선택한 객관식 보기가 모두 초기화됩니다. 처음부터 다시 푸시겠습니까?";
      document.getElementById("modalActions").innerHTML = `
        <button
          type="button"
          onclick="closeModal()"
          class="px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-sm font-semibold cursor-pointer"
        >
          취소
        </button>
        <button
          type="button"
          onclick="resetAllQuiz()"
          class="px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-sm font-semibold cursor-pointer"
        >
          초기화하기
        </button>
      `;
      const modal = document.getElementById("customModal");
      modal.classList.remove("hidden");
      modal.classList.add("flex");
    }

    function closeModal() {
      const modal = document.getElementById("customModal");
      modal.classList.add("hidden");
      modal.classList.remove("flex");
    }

    function escapeHtml(str) {
      return str
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    // 앱 시작
    window.addEventListener("DOMContentLoaded", init);
  </script>
</body>
</html>
