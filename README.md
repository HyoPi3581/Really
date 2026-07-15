<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>대정고등학교 모의국회 표결 시스템</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome for icons -->
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <!-- Google Fonts Noto Sans KR -->
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@300;400;500;700;900&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Noto Sans KR', 'sans-serif'],
                    },
                    colors: {
                        assemblyNavy: '#0A1224',
                        assemblyDark: '#111827',
                        assemblyGold: '#C5A880',
                    }
                }
            }
        }
    </script>
    <style>
        /* 국회 스타일 전광판 스크롤바 및 효과 */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #111827;
        }
        ::-webkit-scrollbar-thumb {
            background: #374151;
            border-radius: 4px;
        }
        .glow-green { text-shadow: 0 0 15px rgba(52, 211, 153, 0.6); }
        .glow-red { text-shadow: 0 0 15px rgba(248, 113, 113, 0.6); }
        .glow-yellow { text-shadow: 0 0 15px rgba(251, 191, 36, 0.6); }
    </style>
</head>
<body class="bg-assemblyNavy text-gray-100 font-sans min-h-screen flex flex-col overflow-x-hidden">

    <!-- 메인 네비게이션 및 로고 영역 -->
    <header class="bg-slate-900 border-b border-gray-800 shadow-xl px-4 py-3 shrink-0">
        <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-4">
            <div class="flex items-center gap-3">
                <!-- 주황색 국회 의사당 벡터(SVG) 엠블럼 -->
                <div class="w-14 h-14 rounded-full border-2 border-orange-500 bg-slate-950 flex items-center justify-center p-1 shadow-lg shadow-orange-500/20 shrink-0">
                    <svg class="w-full h-full" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <defs>
                            <linearGradient id="orangeGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                                <stop offset="0%" stop-color="#f97316" />
                                <stop offset="100%" stop-color="#fdba74" />
                            </linearGradient>
                            <linearGradient id="domeGrad" x1="0%" y1="0%" x2="0%" y2="100%">
                                <stop offset="0%" stop-color="#fed7aa" />
                                <stop offset="100%" stop-color="#f97316" />
                            </linearGradient>
                        </defs>
                        <!-- 바깥 장식 원 -->
                        <circle cx="50" cy="50" r="46" stroke="url(#orangeGrad)" stroke-width="2" />
                        <circle cx="50" cy="50" r="42" stroke="url(#orangeGrad)" stroke-width="1" stroke-dasharray="2 3" opacity="0.6" />
                        
                        <!-- 국회의사당 돔 -->
                        <path d="M 28 35 A 22 17 0 0 1 72 35 Z" fill="url(#domeGrad)" />
                        <!-- 돔 지붕 기둥선 디테일 -->
                        <path d="M 50 18 L 50 35" stroke="#7c2d12" stroke-width="0.8" opacity="0.4" />
                        <path d="M 50 18 Q 41 21 40 35" stroke="#7c2d12" stroke-width="0.8" opacity="0.4" />
                        <path d="M 50 18 Q 59 21 60 35" stroke="#7c2d12" stroke-width="0.8" opacity="0.4" />
                        <path d="M 50 18 Q 33 24 31 35" stroke="#7c2d12" stroke-width="0.8" opacity="0.4" />
                        <path d="M 50 18 Q 67 24 69 35" stroke="#7c2d12" stroke-width="0.8" opacity="0.4" />

                        <!-- 상단 보 -->
                        <rect x="24" y="35" width="52" height="4" rx="1" fill="url(#orangeGrad)" />
                        
                        <!-- 열주 기둥 (8개) -->
                        <rect x="28" y="39" width="2.5" height="23" fill="url(#orangeGrad)" />
                        <rect x="34" y="39" width="2.5" height="23" fill="url(#orangeGrad)" />
                        <rect x="40" y="39" width="2.5" height="23" fill="url(#orangeGrad)" />
                        <rect x="46" y="39" width="2.5" height="23" fill="url(#orangeGrad)" />
                        <rect x="52" y="39" width="2.5" height="23" fill="url(#orangeGrad)" />
                        <rect x="58" y="39" width="2.5" height="23" fill="url(#orangeGrad)" />
                        <rect x="64" y="39" width="2.5" height="23" fill="url(#orangeGrad)" />
                        <rect x="70" y="39" width="2.5" height="23" fill="url(#orangeGrad)" />
                        
                        <!-- 하단 계단형 기단부 -->
                        <rect x="22" y="62" width="56" height="5" rx="1" fill="url(#orangeGrad)" />
                        <rect x="18" y="67" width="64" height="4" rx="1" fill="url(#orangeGrad)" />
                        <rect x="14" y="71" width="72" height="4" rx="1" fill="url(#orangeGrad)" />
                    </svg>
                </div>
                <div>
                    <h1 class="text-xl sm:text-2xl font-black text-white tracking-widest flex items-center gap-2">
                        대정고등학교 <span class="text-orange-500">모의국회</span>
                    </h1>
                    <p class="text-xs text-gray-400">Daejeong High School Mock Assembly</p>
                </div>
            </div>

            <!-- 모드 탭 전환기 -->
            <div class="flex bg-slate-800 rounded-lg p-1 border border-gray-700">
                <button id="tab-voter" class="px-4 py-1.5 rounded-md text-sm font-bold transition-all bg-orange-500 text-slate-950 shadow">
                    <i class="fa-solid fa-user-pen mr-1"></i> 의원 투표 화면
                </button>
                <button id="tab-scoreboard" class="px-4 py-1.5 rounded-md text-sm font-bold transition-all text-gray-400 hover:text-white">
                    <i class="fa-solid fa-chart-column mr-1"></i> 메인 전광판 / 관리자
                </button>
            </div>
        </div>
    </header>

    <!-- 실시간 클라우드 / 로컬 모드 안내 바 -->
    <div class="bg-slate-950/80 px-4 py-1.5 text-center text-xs text-gray-400 border-b border-slate-900 flex justify-center items-center gap-2 shrink-0">
        <span class="inline-block w-2.5 h-2.5 rounded-full bg-emerald-400 shadow-[0_0_8px_#34d399]" id="status-dot"></span>
        <span id="status-text">로컬 실시간 엔진 활성화됨 (동일 기기 브라우저 테스트 및 독립 작동 가능)</span>
        <button id="cloud-info-btn" class="text-orange-500 hover:underline ml-1">상세 정보</button>
    </div>

    <!-- 메인 컨텐츠 영역 -->
    <main class="flex-grow p-4 max-w-7xl mx-auto w-full flex flex-col justify-start">

        <!-- [의원 투표 모드] -->
        <section id="view-voter" class="w-full max-w-lg mx-auto flex-grow flex flex-col justify-center py-6">
            
            <!-- 로그인/입장 화면 -->
            <div id="voter-login-card" class="bg-slate-900 border border-gray-800 rounded-2xl p-6 shadow-2xl relative overflow-hidden">
                <div class="absolute top-0 left-0 w-full h-1.5 bg-gradient-to-r from-orange-600 via-orange-400 to-orange-500"></div>
                <div class="text-center mb-6 mt-2">
                    <div class="inline-flex items-center justify-center w-16 h-16 rounded-full bg-slate-800 border border-gray-700 mb-3">
                        <i class="fa-solid fa-building-columns text-orange-500 text-2xl"></i>
                    </div>
                    <h2 class="text-xl font-bold text-white">모의국회 국회의원 등록</h2>
                    <p class="text-sm text-gray-400 mt-1">학번과 이름을 입력하여 모의의회에 입장하십시오.</p>
                </div>

                <form id="voter-login-form" class="space-y-4">
                    <div>
                        <label class="block text-xs font-bold text-gray-300 uppercase tracking-wider mb-2">학번 (예: 10101)</label>
                        <div class="relative">
                            <span class="absolute inset-y-0 left-0 flex items-center pl-3 text-gray-500">
                                <i class="fa-solid fa-address-card"></i>
                            </span>
                            <input type="text" id="input-student-id" required pattern="[0-9]+" placeholder="학번 5자리를 입력하세요" 
                                   class="w-full pl-10 pr-4 py-3 bg-slate-950 border border-gray-700 rounded-xl text-white placeholder-gray-500 focus:outline-none focus:border-orange-500 transition-colors">
                        </div>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-gray-300 uppercase tracking-wider mb-2">이름 (실명)</label>
                        <div class="relative">
                            <span class="absolute inset-y-0 left-0 flex items-center pl-3 text-gray-500">
                                <i class="fa-solid fa-user"></i>
                            </span>
                            <input type="text" id="input-student-name" required placeholder="이름을 입력하세요" 
                                   class="w-full pl-10 pr-4 py-3 bg-slate-950 border border-gray-700 rounded-xl text-white placeholder-gray-500 focus:outline-none focus:border-orange-500 transition-colors">
                        </div>
                    </div>
                    <button type="submit" class="w-full py-3.5 bg-gradient-to-r from-orange-600 to-orange-500 hover:from-orange-500 hover:to-orange-400 text-slate-950 font-black rounded-xl shadow-lg transition-all transform active:scale-95 text-base mt-2">
                        모의의회 참여하기 <i class="fa-solid fa-arrow-right ml-1"></i>
                    </button>
                </form>
            </div>

            <!-- 투표 참여 패널 (로그인 성공 후 표시) -->
            <div id="voter-panel-card" class="hidden bg-slate-900 border border-gray-800 rounded-2xl p-6 shadow-2xl relative overflow-hidden">
                <div class="absolute top-0 left-0 w-full h-1.5 bg-gradient-to-r from-orange-600 via-orange-400 to-orange-500"></div>
                
                <!-- 의원 정보 및 로그아웃 -->
                <div class="flex items-center justify-between border-b border-gray-800 pb-4 mb-5">
                    <div class="flex items-center gap-2">
                        <span class="px-2 py-1 bg-orange-500/10 text-orange-500 text-xs font-bold rounded border border-orange-500/30">국회의원</span>
                        <div class="text-white font-bold">
                            <span id="voter-info-id" class="text-gray-400 mr-1"></span>
                            <span id="voter-info-name"></span>
                        </div>
                    </div>
                    <button id="btn-voter-logout" class="text-xs text-gray-400 hover:text-rose-400 transition-colors flex items-center gap-1">
                        <i class="fa-solid fa-right-from-bracket"></i> 퇴장
                    </button>
                </div>

                <!-- 현재 진행 중인 안건 정보 -->
                <div class="bg-slate-950 border border-slate-800 rounded-xl p-4 mb-6">
                    <span class="text-xs font-bold text-orange-500 tracking-wider block mb-1 uppercase"><i class="fa-solid fa-file-invoice mr-1"></i> 현재 심의 중인 안건</span>
                    <h3 id="voter-bill-title" class="text-base sm:text-lg font-bold text-white leading-snug">
                        등록된 안건이 없습니다.
                    </h3>
                </div>

                <!-- 상태별 투표 인터페이스 -->
                <div id="voter-vote-section">
                    <!-- 투표 마감 상태 -->
                    <div id="voter-status-closed" class="text-center py-6 space-y-3">
                        <div class="inline-flex items-center justify-center w-14 h-14 rounded-full bg-slate-800 text-gray-400 border border-gray-700">
                            <i class="fa-solid fa-lock text-xl"></i>
                        </div>
                        <div>
                            <h4 class="text-lg font-bold text-gray-300">현재 투표가 진행 중이지 않습니다.</h4>
                            <p class="text-sm text-gray-500 mt-1">의장님의 투표 개시 선언을 기다려주십시오.</p>
                        </div>
                    </div>

                    <!-- 투표 진행 상태 -->
                    <div id="voter-status-open" class="hidden space-y-4">
                        <p class="text-sm text-center text-gray-300 mb-2">원하시는 의사를 클릭하면 즉시 반영됩니다.</p>
                        
                        <!-- 찬성 버튼 -->
                        <button id="btn-vote-pro" class="w-full flex items-center justify-between p-4 bg-emerald-950/30 border border-emerald-800/50 hover:bg-emerald-950/60 active:bg-emerald-900/60 text-emerald-400 rounded-xl font-bold transition-all transform active:scale-[0.98]">
                            <span class="flex items-center gap-3 text-lg">
                                <span class="w-4 h-4 rounded-full bg-emerald-400 flex items-center justify-center text-xs">●</span>
                                찬성 (PRO)
                            </span>
                            <i class="fa-solid fa-circle-check text-2xl" id="check-pro"></i>
                        </button>

                        <!-- 반대 버튼 -->
                        <button id="btn-vote-con" class="w-full flex items-center justify-between p-4 bg-rose-950/30 border border-rose-800/50 hover:bg-rose-950/60 active:bg-rose-900/60 text-rose-400 rounded-xl font-bold transition-all transform active:scale-[0.98]">
                            <span class="flex items-center gap-3 text-lg">
                                <span class="w-4 h-4 rounded-full bg-rose-400 flex items-center justify-center text-xs">●</span>
                                반대 (CON)
                            </span>
                            <i class="fa-solid fa-circle-xmark text-2xl" id="check-con"></i>
                        </button>

                        <!-- 기권 버튼 -->
                        <button id="btn-vote-abstain" class="w-full flex items-center justify-between p-4 bg-amber-950/30 border border-amber-800/50 hover:bg-amber-950/60 active:bg-amber-900/60 text-amber-400 rounded-xl font-bold transition-all transform active:scale-[0.98]">
                            <span class="flex items-center gap-3 text-lg">
                                <span class="w-4 h-4 rounded-full bg-amber-400 flex items-center justify-center text-xs">●</span>
                                기권 (ABSTAIN)
                            </span>
                            <i class="fa-solid fa-circle-minus text-2xl" id="check-abstain"></i>
                        </button>

                        <div id="voter-selected-alert" class="hidden mt-4 p-3 bg-slate-950 border border-gray-800 rounded-lg text-center text-sm text-gray-400">
                            의원님은 현재 <span id="my-vote-badge" class="font-bold text-white px-2 py-0.5 rounded ml-1"></span> 상태입니다.
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- [전광판 및 관리자 모드] -->
        <section id="view-scoreboard" class="hidden w-full space-y-6 flex-grow flex flex-col justify-start">
            
            <!-- 상단 헤더 전광판 프레임 (국회 전광판 디자인) -->
            <div id="scoreboard-header-container" class="bg-slate-950 border-4 border-slate-800 rounded-xl shadow-2xl p-4 sm:p-6 overflow-hidden transition-all duration-300">
                <div class="border-b border-gray-800 pb-4 mb-4 flex flex-col md:flex-row md:items-center md:justify-between gap-4">
                    <div class="flex items-center gap-4">
                        <!-- 주황색 국회 의사당 벡터(SVG) 엠블럼 -->
                        <div class="w-16 h-16 rounded-full border-2 border-orange-500 bg-slate-950 flex items-center justify-center p-1 shadow-lg shadow-orange-500/20 shrink-0">
                            <svg class="w-full h-full" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
                                <circle cx="50" cy="50" r="46" stroke="url(#orangeGrad)" stroke-width="2" />
                                <circle cx="50" cy="50" r="42" stroke="url(#orangeGrad)" stroke-width="1" stroke-dasharray="2 3" opacity="0.6" />
                                
                                <path d="M 28 35 A 22 17 0 0 1 72 35 Z" fill="url(#domeGrad)" />
                                <path d="M 50 18 L 50 35" stroke="#7c2d12" stroke-width="0.8" opacity="0.4" />
                                <path d="M 50 18 Q 41 21 40 35" stroke="#7c2d12" stroke-width="0.8" opacity="0.4" />
                                <path d="M 50 18 Q 59 21 60 35" stroke="#7c2d12" stroke-width="0.8" opacity="0.4" />
                                <path d="M 50 18 Q 33 24 31 35" stroke="#7c2d12" stroke-width="0.8" opacity="0.4" />
                                <path d="M 50 18 Q 67 24 69 35" stroke="#7c2d12" stroke-width="0.8" opacity="0.4" />

                                <rect x="24" y="35" width="52" height="4" rx="1" fill="url(#orangeGrad)" />
                                
                                <rect x="28" y="39" width="2.5" height="23" fill="url(#orangeGrad)" />
                                <rect x="34" y="39" width="2.5" height="23" fill="url(#orangeGrad)" />
                                <rect x="40" y="39" width="2.5" height="23" fill="url(#orangeGrad)" />
                                <rect x="46" y="39" width="2.5" height="23" fill="url(#orangeGrad)" />
                                <rect x="52" y="39" width="2.5" height="23" fill="url(#orangeGrad)" />
                                <rect x="58" y="39" width="2.5" height="23" fill="url(#orangeGrad)" />
                                <rect x="64" y="39" width="2.5" height="23" fill="url(#orangeGrad)" />
                                <rect x="70" y="39" width="2.5" height="23" fill="url(#orangeGrad)" />
                                
                                <rect x="22" y="62" width="56" height="5" rx="1" fill="url(#orangeGrad)" />
                                <rect x="18" y="67" width="64" height="4" rx="1" fill="url(#orangeGrad)" />
                                <rect x="14" y="71" width="72" height="4" rx="1" fill="url(#orangeGrad)" />
                            </svg>
                        </div>
                        <div>
                            <div id="board-logo-text" class="text-xl md:text-3xl font-black text-white tracking-widest flex items-center gap-2 transition-all duration-300">
                                대정고등학교 <span class="text-orange-500">모의국회 표결 전광판</span>
                            </div>
                            <p class="text-xs text-gray-400 mt-1 uppercase tracking-wider">National Assembly-style Electronic Scoreboard</p>
                        </div>
                    </div>
                    <!-- 상태 뱃지 -->
                    <div class="flex flex-wrap items-center gap-2">
                        <span id="board-status-badge" class="px-3 py-1 bg-red-950/50 text-red-400 border border-red-800/50 rounded-full text-xs font-bold flex items-center gap-1.5">
                            <span class="inline-block w-2 h-2 rounded-full bg-red-500"></span> 투표 대기 중
                        </span>
                        <span id="board-lock-badge" class="px-3 py-1 bg-slate-900 text-gray-400 border border-slate-700 rounded-full text-xs font-bold flex items-center gap-1.5">
                            <i class="fa-solid fa-lock-open text-xs"></i> 재적 인원 미확정
                        </span>
                    </div>
                </div>

                <!-- 안건 표시 전광판 -->
                <div class="bg-neutral-900 border border-orange-600/30 rounded-lg p-4 mb-6 text-center shadow-inner relative">
                    <div class="absolute top-2 left-3 text-[10px] text-orange-500/70 font-mono tracking-wider">CURRENT BILL</div>
                    <h2 id="board-bill-title" class="text-xl sm:text-3xl font-black text-orange-400 px-4 py-1.5 tracking-wide leading-relaxed transition-all duration-300">
                        독점규제 및 공정거래에 관한 법률 전부개정법률안(대안)
                    </h2>
                </div>

                <!-- 통계 전광판 헤더 그리드 -->
                <div id="scoreboard-stats-grid" class="grid grid-cols-2 md:grid-cols-5 gap-3 mb-6 transition-all duration-300">
                    <!-- 재적 -->
                    <div class="bg-[#121926] border border-gray-800 rounded-xl p-4 text-center flex flex-col justify-center">
                        <div class="text-xs sm:text-sm text-gray-400 font-bold mb-1">재적 의원</div>
                        <div class="text-2xl sm:text-4xl md:text-5xl font-black text-white" id="stat-registered">0 <span class="text-lg font-normal text-gray-500">인</span></div>
                    </div>
                    <!-- 재석 -->
                    <div class="bg-[#121926] border border-gray-800 rounded-xl p-4 text-center flex flex-col justify-center">
                        <div class="text-xs sm:text-sm text-gray-400 font-bold mb-1">재석 의원</div>
                        <div class="text-2xl sm:text-4xl md:text-5xl font-black text-white animate-pulse" id="stat-present">0 <span class="text-lg font-normal text-gray-500">인</span></div>
                    </div>
                    <!-- 찬성 -->
                    <div class="bg-emerald-950/20 border border-emerald-900/30 rounded-xl p-4 text-center flex flex-col justify-center">
                        <div class="text-xs sm:text-sm text-emerald-400/80 font-bold mb-1">찬성 (PRO)</div>
                        <div class="text-2xl sm:text-4xl md:text-5xl font-black text-emerald-400 glow-green" id="stat-pro">0 <span class="text-lg font-normal text-emerald-600">인</span></div>
                    </div>
                    <!-- 반대 -->
                    <div class="bg-rose-950/20 border border-rose-900/30 rounded-xl p-4 text-center flex flex-col justify-center">
                        <div class="text-xs sm:text-sm text-rose-400/80 font-bold mb-1">반대 (CON)</div>
                        <div class="text-2xl sm:text-4xl md:text-5xl font-black text-rose-400 glow-red" id="stat-con">0 <span class="text-lg font-normal text-rose-600">인</span></div>
                    </div>
                    <!-- 기권 -->
                    <div class="bg-amber-950/20 border border-amber-900/30 rounded-xl p-4 text-center col-span-2 md:col-span-1 flex flex-col justify-center">
                        <div class="text-xs sm:text-sm text-amber-400/80 font-bold mb-1">기권 (ABSTAIN)</div>
                        <div class="text-2xl sm:text-4xl md:text-5xl font-black text-amber-400 glow-yellow" id="stat-abstain">0 <span class="text-lg font-normal text-amber-600">인</span></div>
                    </div>
                </div>

                <!-- 찬성/반대/기권/미투표 실시간 실명 명단 전광판 -->
                <div id="scoreboard-lists-grid" class="grid grid-cols-1 lg:grid-cols-3 gap-4 transition-all duration-300">
                    
                    <!-- 찬성 명단 상자 -->
                    <div id="box-pro" class="bg-slate-900 border border-emerald-950 rounded-xl p-4 flex flex-col min-h-[250px] transition-all duration-300">
                        <div class="flex items-center justify-between border-b border-emerald-900/30 pb-2 mb-3">
                            <span class="text-emerald-400 font-bold text-sm sm:text-base flex items-center gap-1.5">
                                <span class="w-3.5 h-3.5 rounded-full bg-emerald-500 inline-block"></span>
                                찬성 의원 명단
                            </span>
                            <span id="badge-pro-count" class="text-xs bg-emerald-950 text-emerald-400 border border-emerald-800 px-2 py-0.5 rounded font-bold">0명</span>
                        </div>
                        <div class="flex-grow overflow-y-auto max-h-[300px] grid grid-cols-2 gap-2 text-sm text-emerald-300 transition-all duration-300" id="list-pro">
                            <div class="col-span-2 text-center text-gray-600 py-10">찬성 투표자가 없습니다.</div>
                        </div>
                    </div>

                    <!-- 반대 명단 상자 -->
                    <div id="box-con" class="bg-slate-900 border border-rose-950 rounded-xl p-4 flex flex-col min-h-[250px] transition-all duration-300">
                        <div class="flex items-center justify-between border-b border-rose-900/30 pb-2 mb-3">
                            <span class="text-rose-400 font-bold text-sm sm:text-base flex items-center gap-1.5">
                                <span class="w-3.5 h-3.5 rounded-full bg-rose-500 inline-block"></span>
                                반대 의원 명단
                            </span>
                            <span id="badge-con-count" class="text-xs bg-rose-950 text-rose-400 border border-rose-800 px-2 py-0.5 rounded font-bold">0명</span>
                        </div>
                        <div class="flex-grow overflow-y-auto max-h-[300px] grid grid-cols-2 gap-2 text-sm text-rose-300 transition-all duration-300" id="list-con">
                            <div class="col-span-2 text-center text-gray-600 py-10">반대 투표자가 없습니다.</div>
                        </div>
                    </div>

                    <!-- 기권 명단 상자 -->
                    <div id="box-abstain" class="bg-slate-900 border border-amber-950 rounded-xl p-4 flex flex-col min-h-[250px] transition-all duration-300">
                        <div class="flex items-center justify-between border-b border-amber-900/30 pb-2 mb-3">
                            <span class="text-amber-400 font-bold text-sm sm:text-base flex items-center gap-1.5">
                                <span class="w-3.5 h-3.5 rounded-full bg-amber-500 inline-block"></span>
                                기권 의원 명단
                            </span>
                            <span id="badge-abstain-count" class="text-xs bg-amber-950 text-amber-400 border border-amber-800 px-2 py-0.5 rounded font-bold">0명</span>
                        </div>
                        <div class="flex-grow overflow-y-auto max-h-[300px] grid grid-cols-2 gap-2 text-sm text-amber-300 transition-all duration-300" id="list-abstain">
                            <div class="col-span-2 text-center text-gray-600 py-10">기권 투표자가 없습니다.</div>
                        </div>
                    </div>

                    <!-- 미투표/대기 인원 명단 (전광판 하단 전체 폭 표시) -->
                    <div class="lg:col-span-3 bg-slate-900 border border-slate-800 rounded-xl p-4 flex flex-col">
                        <div class="flex items-center justify-between border-b border-gray-800 pb-2 mb-3">
                            <span class="text-gray-400 font-bold text-sm flex items-center gap-1.5">
                                <span class="w-3.5 h-3.5 rounded-full bg-slate-500 inline-block"></span>
                                미투표 / 대기 의원 명단 (재석 상태)
                            </span>
                            <span id="badge-waiting-count" class="text-xs bg-slate-950 text-gray-400 border border-gray-800 px-2 py-0.5 rounded font-bold">0명</span>
                        </div>
                        <div class="flex-grow overflow-y-auto max-h-[150px] flex flex-wrap gap-2 text-xs text-gray-400" id="list-waiting">
                            <div class="text-center text-gray-600 py-4 w-full">대기 중인 의원이 없습니다.</div>
                        </div>
                    </div>

                </div>
            </div>

            <!-- 하단부: 컨트롤 패널 및 대시보드 모드 안내 패널 (대시보드 전용 모드 전환 시 통째로 숨김 처리) -->
            <div id="admin-controls-row" class="grid grid-cols-1 md:grid-cols-12 gap-6 transition-all duration-300">
                <!-- 대시보드 전용 모드 안내판 (기존 QR코드 영역 대체) -->
                <div class="md:col-span-5 bg-slate-900 border border-gray-800 rounded-xl p-5 flex flex-col justify-center items-center text-center shadow-lg">
                    <div class="inline-flex items-center justify-center w-12 h-12 rounded-full mb-3 bg-orange-950/50 text-orange-500 border border-orange-800/50">
                        <i class="fa-solid fa-desktop text-xl"></i>
                    </div>
                    <h3 class="text-base font-bold text-white mb-2"><i class="fa-solid fa-circle-play text-orange-500 mr-1.5"></i> 전광판 대시보드 모드</h3>
                    <p class="text-xs text-gray-400 mb-5 leading-relaxed">
                        대형 스크린이나 빔 프로젝터에 띄울 때 유용합니다.<br>
                        관리자 설정 버튼들을 감추고 의원 투표 대시보드만 스크린 가득 크게 보여줍니다.
                    </p>
                    
                    <button id="btn-enter-dashboard" class="w-full py-3 bg-gradient-to-r from-orange-600 to-orange-500 hover:from-orange-500 hover:to-orange-400 text-slate-950 font-black rounded-xl shadow-lg transition-all transform active:scale-95 text-sm flex items-center justify-center gap-2">
                        <i class="fa-solid fa-display"></i> 대시보드 모드 전환
                    </button>
                </div>

                <!-- 의장/관리자 실시간 통제판 -->
                <div class="md:col-span-7 bg-slate-900 border border-gray-800 rounded-xl p-5 shadow-lg flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between border-b border-gray-800 pb-3 mb-4">
                            <h3 class="text-base font-bold text-white"><i class="fa-solid fa-toolbox text-orange-500 mr-1.5"></i> 의장/관리자 컨트롤 데스크</h3>
                            <span class="px-2 py-0.5 bg-slate-950 text-gray-500 text-[10px] font-mono rounded">ADMIN ONLY</span>
                        </div>

                        <!-- 안건 관리 -->
                        <div class="mb-4">
                            <label class="block text-xs font-bold text-gray-300 uppercase mb-2">상정 안건 편집</label>
                            <div class="flex gap-2">
                                <input type="text" id="admin-input-bill" value="대정고등학교 학생 복지 및 학내 편의 시설 확충에 관한 조례안" 
                                       class="flex-grow px-3 py-2 bg-slate-950 border border-gray-700 rounded-lg text-sm text-white focus:outline-none focus:border-orange-500">
                                <button id="btn-admin-bill-update" class="px-4 py-2 bg-orange-500 hover:bg-orange-400 text-slate-950 font-bold rounded-lg text-sm transition-colors whitespace-nowrap">
                                    안건 변경
                                </button>
                            </div>
                        </div>

                        <!-- 핵심 의회 흐름 통제 버튼들 -->
                        <div class="grid grid-cols-2 gap-3 mb-4">
                            <!-- 재적 인원 결정 버튼 -->
                            <button id="admin-btn-lock" class="p-3 bg-indigo-900/40 border border-indigo-800/40 hover:bg-indigo-950 text-indigo-400 rounded-xl text-xs sm:text-sm font-bold flex flex-col items-center justify-center gap-1.5 transition-all">
                                <i class="fa-solid fa-users text-lg"></i>
                                <span id="admin-lock-text">재적 인원 확정하기</span>
                            </button>

                            <!-- 투표 상태 활성화 버튼 -->
                            <button id="admin-btn-vote" class="p-3 bg-emerald-900/40 border border-emerald-800/40 hover:bg-emerald-950 text-emerald-400 rounded-xl text-xs sm:text-sm font-bold flex flex-col items-center justify-center gap-1.5 transition-all">
                                <i class="fa-solid fa-play text-lg"></i>
                                <span id="admin-vote-text">투표 개시 선언</span>
                            </button>
                        </div>
                    </div>

                    <!-- 전체 초기화 액션 -->
                    <div class="pt-4 border-t border-gray-800 grid grid-cols-2 gap-3">
                        <button id="btn-admin-clear-votes" class="py-2.5 bg-slate-800 hover:bg-slate-700 text-gray-300 font-bold rounded-lg text-xs transition-colors">
                            <i class="fa-solid fa-arrows-rotate mr-1"></i> 의원 투표값만 초기화
                        </button>
                        <button id="btn-admin-reset-full" class="py-2.5 bg-rose-950/40 border border-rose-900/40 hover:bg-rose-950/80 text-rose-400 font-bold rounded-lg text-xs transition-colors">
                            <i class="fa-solid fa-trash-can mr-1"></i> 전체 의원 명단 초기화
                        </button>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- 대시보드 전용 모드일 때만 공중에 나타나는 플로팅 "되돌아가기" 버튼 -->
    <button id="btn-exit-dashboard" class="hidden fixed bottom-6 right-6 px-6 py-3.5 bg-slate-900/95 hover:bg-slate-800 text-orange-500 border border-orange-500/50 rounded-full shadow-2xl font-black text-sm transition-all flex items-center gap-2 z-50 transform hover:scale-105 active:scale-95 animate-bounce">
        <i class="fa-solid fa-arrow-rotate-left"></i> 🛠️ 관리자 제어 화면으로 복귀
    </button>

    <!-- [공용 모달 얼럿 시스템 (Browser alert/confirm 대체)] -->
    <div id="custom-modal" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-black/70 backdrop-blur-xs p-4">
        <div class="bg-slate-900 border border-gray-800 rounded-2xl max-w-sm w-full p-6 shadow-2xl transform transition-transform scale-95 relative">
            <div class="text-center">
                <div id="modal-icon-container" class="inline-flex items-center justify-center w-12 h-12 rounded-full mb-3">
                    <!-- Dynamic icon -->
                </div>
                <h3 id="modal-title" class="text-lg font-bold text-white mb-2">안내</h3>
                <p id="modal-message" class="text-sm text-gray-400 leading-relaxed mb-6"></p>
                <div class="flex gap-3" id="modal-buttons-container">
                    <!-- Dynamic buttons -->
                </div>
            </div>
        </div>
    </div>

    <!-- [관리자 비밀번호 입력 모달] -->
    <div id="password-modal" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-black/80 backdrop-blur-xs p-4">
        <div class="bg-slate-900 border border-gray-800 rounded-2xl max-w-sm w-full p-6 shadow-2xl relative">
            <div class="text-center">
                <div class="inline-flex items-center justify-center w-12 h-12 rounded-full mb-3 bg-orange-950/50 text-orange-500 border border-orange-800/50">
                    <i class="fa-solid fa-lock text-xl"></i>
                </div>
                <h3 class="text-lg font-bold text-white mb-2">관리자 인증</h3>
                <p class="text-sm text-gray-400 leading-relaxed mb-4">전광판 및 제어판에 진입하려면<br>비밀번호 4자리를 입력하십시오.</p>
                
                <input type="password" id="input-admin-password" maxlength="4" placeholder="••••" 
                       class="w-full text-center text-3xl tracking-widest py-3 bg-slate-950 border border-gray-700 rounded-xl text-white focus:outline-none focus:border-orange-500 transition-colors mb-5">
                
                <div class="flex gap-3">
                    <!-- 되돌아가기 (Go back to Voter screen) -->
                    <button id="btn-password-back" class="w-1/2 py-2.5 bg-slate-800 hover:bg-slate-700 text-white rounded-lg text-sm font-bold transition-all flex items-center justify-center gap-1">
                        <i class="fa-solid fa-rotate-left"></i> 되돌아가기
                    </button>
                    <!-- 확인 (Confirm) -->
                    <button id="btn-password-submit" class="w-1/2 py-2.5 bg-orange-500 hover:bg-orange-400 text-slate-950 font-black rounded-lg text-sm transition-all flex items-center justify-center gap-1">
                        <i class="fa-solid fa-key"></i> 인증하기
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- [클라우드 저장 정보 모달] -->
    <div id="cloud-info-modal" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-black/70 backdrop-blur-xs p-4">
        <div class="bg-slate-900 border border-gray-800 rounded-2xl max-w-md w-full p-6 shadow-2xl relative">
            <button id="btn-cloud-modal-close" class="absolute top-4 right-4 text-gray-500 hover:text-white">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
            <h3 class="text-lg font-bold text-white mb-4 flex items-center gap-2">
                <i class="fa-solid fa-cloud text-orange-500"></i> 실시간 의회 네트워크 안내
            </h3>
            <div class="text-sm text-gray-300 space-y-3 leading-relaxed">
                <p>본 표결 프로그램은 동일 브라우저 내에서 <strong>의원 투표 탭</strong>과 <strong>메인 전광판 탭</strong>을 각각 켜서 시뮬레이션할 수 있도록 뛰어난 로컬 실시간 중계 엔진을 포함하고 있습니다.</p>
                <p class="text-orange-500 font-bold"><i class="fa-solid fa-circle-info mr-1"></i> 실제 다수의 모바일 기기(QR 스캔 접속)를 동시 연동하여 실시간 모의국회를 원격으로 진행하는 방법:</p>
                <p>본 플랫폼 환경(Firebase Config 및 App ID가 환경 변수로 설정된 상태)에서는 무선망을 통해 전세계의 어떤 스마트폰에서도 실시간 원격 표결이 완벽히 가동됩니다.</p>
                <div class="bg-slate-950 p-3 rounded-lg border border-gray-800 text-xs text-gray-400">
                    <strong>작동 3요소 규칙:</strong><br>
                    1. QR 코드로 여러 학생들이 동시 접속합니다.<br>
                    2. 관리자 데스크에서 안건을 상정한 후, 입장한 학생 수에 맞춰 <strong class="text-indigo-400">재적 인원 확정</strong>을 누릅니다.<br>
                    3. <strong class="text-emerald-400">투표 개시</strong>를 누르고 표결을 실시간 감상하십시오!
                </div>
            </div>
            <button id="btn-cloud-modal-ok" class="w-full mt-5 py-2.5 bg-orange-500 hover:bg-orange-400 text-slate-950 font-bold rounded-lg text-sm transition-colors">
                확인 후 돌아가기
            </button>
        </div>
    </div>

    <!-- 푸터 -->
    <footer class="bg-slate-950 border-t border-gray-900 py-4 px-4 text-center text-xs text-gray-500 shrink-0 flex flex-col sm:flex-row items-center justify-between gap-2 max-w-7xl mx-auto w-full">
        <p>© 2026 대정고등학교 모의국회 운영단. All Rights Reserved.</p>
        <button id="btn-footer-admin-link" class="text-gray-600 hover:text-orange-500 transition-colors font-bold flex items-center gap-1">
            <i class="fa-solid fa-key"></i> 선생님 전광판 모드 열기
        </button>
    </footer>

    <!-- Real-time Synchronization Script (Pure JS + Cloud Option) -->
    <script type="module">
        // Firebase modules from official instructions
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, getDoc, setDoc, updateDoc, deleteDoc, onSnapshot, collection, writeBatch } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Global Variables
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'daejeong-mock-assembly';
        let firebaseConfig = null;
        let db = null;
        let auth = null;
        let currentUser = null;

        // Try parsing Firebase configuration injected by the environment
        try {
            if (typeof __firebase_config !== 'undefined' && __firebase_config) {
                firebaseConfig = JSON.parse(__firebase_config);
            }
        } catch (e) {
            console.warn("Firebase config not parsed, entering pure high-fidelity simulator mode.", e);
        }

        // State variables (Will sync with Cloud if config exists, otherwise LocalStorage is used for high-fidelity offline simulation)
        let state = {
            billTitle: "대정고등학교 학생 복지 및 학내 편의 시설 확충에 관한 조례안",
            votingActive: false,
            isLocked: false,
            registeredCount: 0
        };

        let participants = []; // Joined members array
        let myInfo = null; // Current logged in student info {studentId, name}
        let isDashboardOnlyMode = false; // 대시보드 전용 모드 플래그

        // 페이지 새로고침 시 이전에 남아있던 관리자 자동 로그인 세션을 완전히 파기하여
        // "메인 전광판/관리자" 진입 시 반드시 패스워드 검증을 거치도록 강제합니다.
        sessionStorage.removeItem('isAdminAuthorized');

        // Custom Modal UI helper instead of forbidden window.alert()
        window.showModal = function(title, message, type = 'info', buttons = null) {
            const modal = document.getElementById('custom-modal');
            const titleEl = document.getElementById('modal-title');
            const msgEl = document.getElementById('modal-message');
            const iconContainer = document.getElementById('modal-icon-container');
            const btnContainer = document.getElementById('modal-buttons-container');

            titleEl.textContent = title;
            msgEl.textContent = message;

            // Configure type specific icons/classes
            if (type === 'error') {
                iconContainer.className = "inline-flex items-center justify-center w-12 h-12 rounded-full mb-3 bg-rose-950/50 text-rose-500 border border-rose-800/50";
                iconContainer.innerHTML = '<i class="fa-solid fa-triangle-exclamation text-xl"></i>';
            } else if (type === 'success') {
                iconContainer.className = "inline-flex items-center justify-center w-12 h-12 rounded-full mb-3 bg-emerald-950/50 text-emerald-500 border border-emerald-800/50";
                iconContainer.innerHTML = '<i class="fa-solid fa-circle-check text-xl"></i>';
            } else {
                iconContainer.className = "inline-flex items-center justify-center w-12 h-12 rounded-full mb-3 bg-orange-950/50 text-orange-500 border border-orange-800/50";
                iconContainer.innerHTML = '<i class="fa-solid fa-circle-info text-xl"></i>';
            }

            // Buttons rendering
            btnContainer.innerHTML = '';
            if (!buttons || buttons.length === 0) {
                buttons = [{
                    text: '확인',
                    class: 'w-full py-2.5 bg-orange-500 hover:bg-orange-400 text-slate-950 font-bold rounded-lg text-sm transition-all',
                    onClick: () => { modal.classList.add('hidden'); }
                }];
            }

            buttons.forEach(btnSpec => {
                const btn = document.createElement('button');
                btn.className = btnSpec.class || 'px-4 py-2 bg-slate-800 hover:bg-slate-700 text-white rounded-lg text-sm font-bold transition-all';
                btn.textContent = btnSpec.text;
                btn.onclick = () => {
                    modal.classList.add('hidden');
                    if (btnSpec.onClick) btnSpec.onClick();
                };
                btnContainer.appendChild(btn);
            });

            modal.classList.remove('hidden');
        };

        window.toggleCloudInfo = function() {
            const el = document.getElementById('cloud-info-modal');
            el.classList.toggle('hidden');
        };

        // Helper functions to get Firebase Doc/Col References dynamically after initialization
        const getStateDocRef = () => doc(db, 'artifacts', appId, 'public', 'data', 'config', 'current');
        const getParticipantsColRef = () => collection(db, 'artifacts', appId, 'public', 'data', 'participants');
        const getParticipantDocRef = (partId) => doc(db, 'artifacts', appId, 'public', 'data', 'participants', partId);

        // 1. Initialize DB Connection & Authentication
        async function initializeDatabase() {
            if (firebaseConfig) {
                try {
                    const app = initializeApp(firebaseConfig);
                    db = getFirestore(app);
                    auth = getAuth(app);

                    // Authentication Step (Mandatory RULE 3: Auth Before Queries)
                    if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                        currentUser = await signInWithCustomToken(auth, __initial_auth_token);
                    } else {
                        currentUser = await signInAnonymously(auth);
                    }

                    document.getElementById('status-dot').className = "inline-block w-2.5 h-2.5 rounded-full bg-emerald-400 shadow-[0_0_8px_#34d399]";
                    document.getElementById('status-text').textContent = "실시간 국회 클라우드 동기화 모드 가동 중 (의원 전원 무선 연동)";
                    setupFirebaseListeners();
                } catch (error) {
                    console.error("Firebase connection failed, falling back to secure Local Simulation Mode:", error);
                    setupLocalSimulator();
                }
            } else {
                setupLocalSimulator();
            }
        }

        // 2. Real-time Firebase Handlers
        function setupFirebaseListeners() {
            // Subscribe to mock assembly state config
            onSnapshot(getStateDocRef(), (snapshot) => {
                if (snapshot.exists()) {
                    state = snapshot.data();
                } else {
                    // Seed initial state if empty
                    setDoc(getStateDocRef(), state);
                }
                renderApp();
            }, (err) => {
                console.error("State listening failed", err);
            });

            // Subscribe to mock assembly participants
            onSnapshot(getParticipantsColRef(), (snapshot) => {
                participants = [];
                snapshot.forEach(doc => {
                    participants.push(doc.data());
                });
                renderApp();
            }, (err) => {
                console.error("Participants listening failed", err);
            });
        }

        // 3. Local High-Fidelity Simulation System (Using localStorage with change listeners)
        function setupLocalSimulator() {
            document.getElementById('status-dot').className = "inline-block w-2.5 h-2.5 rounded-full bg-amber-400 shadow-[0_0_8px_#fbbf24]";
            document.getElementById('status-text').textContent = "실시간 로컬 시뮬레이션 모드 (동일 PC 브라우저 탭 간 완벽 호환)";

            // Initialize using LocalStorage to emulate true DB behavior across browser tabs
            const storedState = localStorage.getItem(`asm_state_${appId}`);
            const storedParticipants = localStorage.getItem(`asm_members_${appId}`);

            if (storedState) {
                state = JSON.parse(storedState);
            } else {
                saveLocalState();
            }

            if (storedParticipants) {
                participants = JSON.parse(storedParticipants);
            } else {
                saveLocalParticipants();
            }

            // Listen to storage events to simulate real-time inter-tab communication
            window.addEventListener('storage', (e) => {
                if (e.key === `asm_state_${appId}`) {
                    state = JSON.parse(e.newValue);
                    renderApp();
                }
                if (e.key === `asm_members_${appId}`) {
                    participants = JSON.parse(e.newValue);
                    renderApp();
                }
            });

            renderApp();
        }

        function saveLocalState() {
            localStorage.setItem(`asm_state_${appId}`, JSON.stringify(state));
            renderApp();
        }

        function saveLocalParticipants() {
            localStorage.setItem(`asm_members_${appId}`, JSON.stringify(participants));
            renderApp();
        }

        // 4. Navigation Views & Hidden Router Setup
        let activeRole = 'voter'; // Default to voter mode for students (Student is always the starting view)

        // Switch View handler with secure password protection
        window.switchView = function(viewName) {
            if (viewName === 'scoreboard') {
                // If not authorized yet, show the password popup first
                if (sessionStorage.getItem('isAdminAuthorized') !== 'true') {
                    openPasswordModal();
                    return; // 비밀번호 인증에 성공하기 전에는 화면 전환을 중단합니다.
                }
                activeRole = 'admin';
            } else {
                activeRole = 'voter';
            }
            renderApp();
        };

        // Password Verification Logic
        window.openPasswordModal = function() {
            document.getElementById('password-modal').classList.remove('hidden');
            const passInput = document.getElementById('input-admin-password');
            passInput.value = '';
            passInput.focus();
        };

        window.closePasswordModal = function() {
            document.getElementById('password-modal').classList.add('hidden');
            // Revert tab highlighting to voter
            activeRole = 'voter';
            renderApp();
        };

        window.verifyAdminPassword = function() {
            const entered = document.getElementById('input-admin-password').value;
            if (entered === '3581') {
                sessionStorage.setItem('isAdminAuthorized', 'true');
                document.getElementById('password-modal').classList.add('hidden');
                activeRole = 'admin';
                renderApp();
                showModal("인증 성공", "대정고등학교 모의국회 관리자 권한이 부여되었습니다.", "success");
            } else {
                document.getElementById('password-modal').classList.add('hidden');
                showModal("인증 실패", "비밀번호가 올바르지 않습니다. 다시 입력해주십시오.", "error", [
                    {
                        text: '다시 시도',
                        class: 'w-full py-2.5 bg-rose-500 hover:bg-rose-400 text-white font-bold rounded-lg text-sm transition-all',
                        onClick: () => { openPasswordModal(); }
                    }
                ]);
            }
        };

        // 5. Voter Portal Actions
        window.registerVoter = async function(event) {
            if (event) {
                event.preventDefault();
                event.stopPropagation();
            }
            
            // 재적 인원이 확정된 상태라면 새로운 의원 입장(등록) 차단
            if (state.isLocked) {
                showModal("입장 불가", "현재 재적 인원이 확정되어 회의가 진행 중이므로, 새로운 의원의 입장이 제한됩니다.", "error");
                return;
            }

            const studentId = document.getElementById('input-student-id').value.trim();
            const name = document.getElementById('input-student-name').value.trim();

            if (!studentId || !name) {
                showModal("오류", "학번과 이름을 올바르게 입력하십시오.", "error");
                return;
            }

            // Create Unique Id for participant
            const partId = `${studentId}_${name}`;

            // Check if student ID already registered
            const isExist = participants.some(p => p.studentId === studentId && p.name !== name);
            if (isExist) {
                showModal("오류", "이미 다른 이름으로 동일한 학번이 의회에 입장되어 있습니다.", "error");
                return;
            }

            myInfo = { id: partId, studentId, name, vote: "", joinedAt: new Date().toISOString() };
            sessionStorage.setItem('assembly_member_session', JSON.stringify(myInfo));

            if (db) {
                try {
                    await setDoc(getParticipantDocRef(partId), myInfo);
                } catch (e) {
                    console.error("Cloud registration failed", e);
                }
            } else {
                // Check if already in local list
                const existingIndex = participants.findIndex(p => p.id === partId);
                if (existingIndex === -1) {
                    participants.push(myInfo);
                } else {
                    myInfo = participants[existingIndex];
                }
                saveLocalParticipants();
            }

            showModal("의원 등록 성공", `${name} 의원님, 대정고등학교 모의국회 입장을 환영합니다!`, "success");
            renderApp();
        };

        window.logoutVoter = async function() {
            if (!myInfo) return;

            // 재적 인원이 확정된 상태라면 기존 의원 무단 퇴장 차단
            if (state.isLocked) {
                showModal("퇴장 불가", "현재 재적 인원이 확정되어 표결이 진행 중이므로 임의로 퇴장하실 수 없습니다.", "error");
                return;
            }

            const targetId = myInfo.id;
            
            // 1. 모바일 기기의 즉각적인 UI 반응성을 위해 로컬 세션 및 상태를 먼저 파기하고 바로 렌더링합니다.
            sessionStorage.removeItem('assembly_member_session');
            myInfo = null;
            renderApp();

            // 2. 이후 백그라운드 데이터베이스에서 의원을 정상 삭제 처리합니다.
            if (db) {
                try {
                    await deleteDoc(getParticipantDocRef(targetId));
                } catch (e) {
                    console.error("Cloud logout failed", e);
                }
            } else {
                participants = participants.filter(p => p.id !== targetId);
                saveLocalParticipants();
            }

            showModal("퇴장 완료", "모의국회 회의실에서 안전하게 퇴장되었습니다.", "success");
        };

        window.castVote = async function(voteChoice) {
            if (!myInfo) {
                showModal("오류", "의원 등록이 해제되었습니다. 다시 입장해주세요.", "error");
                return;
            }
            if (!state.votingActive) {
                showModal("투표 제한", "현재는 투표가 활성화되어 있지 않습니다. 의장의 표결 개시를 기다려주십시오.", "error");
                return;
            }

            // Update local memory
            myInfo.vote = voteChoice;
            sessionStorage.setItem('assembly_member_session', JSON.stringify(myInfo));

            if (db) {
                try {
                    await updateDoc(getParticipantDocRef(myInfo.id), {
                        vote: voteChoice
                    });
                } catch (e) {
                    console.error("Cloud vote submittal failed", e);
                }
            } else {
                const pIdx = participants.findIndex(p => p.id === myInfo.id);
                if (pIdx !== -1) {
                    participants[pIdx].vote = voteChoice;
                    saveLocalParticipants();
                }
            }

            showModal("투표 완료", `의원님의 '${voteChoice}' 의견이 실시간 전광판에 안전하게 전송 및 기록되었습니다.`, "success");
        };

        // 7. Legislative Controls (Admin)
        window.updateBillTitle = async function() {
            const newTitle = document.getElementById('admin-input-bill').value.trim();
            if (!newTitle) {
                showModal("오류", "안건명을 명확하게 적어주십시오.", "error");
                return;
            }

            state.billTitle = newTitle;

            if (db) {
                try {
                    await updateDoc(getStateDocRef(), { billTitle: newTitle });
                } catch (e) {
                    console.error("Cloud state update failed", e);
                }
            } else {
                saveLocalState();
            }
            showModal("안건 상정 완료", "새로운 안건이 성공적으로 전광판 및 각 의원 화면에 송출되었습니다.", "success");
        };

        window.toggleLockRegistered = async function() {
            if (!state.isLocked) {
                // Lock current counts
                const currentParticipantsCount = participants.length;
                if (currentParticipantsCount === 0) {
                    showModal("재적 확정 불가", "현재 입장하여 재석 중인 의원이 0명입니다. 의원이 최소 1명 이상 입장해야 재적 의원 수로 확정할 수 있습니다.", "error");
                    return;
                }

                state.isLocked = true;
                state.registeredCount = currentParticipantsCount;
            } else {
                // Unlock
                state.isLocked = false;
                state.registeredCount = 0;
            }

            if (db) {
                try {
                    await updateDoc(getStateDocRef(), { 
                        isLocked: state.isLocked,
                        registeredCount: state.registeredCount
                    });
                } catch (e) {
                    console.error("Cloud lock state failed", e);
                }
            } else {
                saveLocalState();
            }
        };

        window.toggleVotingActive = async function() {
            state.votingActive = !state.votingActive;

            if (db) {
                try {
                    await updateDoc(getStateDocRef(), { votingActive: state.votingActive });
                } catch (e) {
                    console.error("Cloud voting toggle failed", e);
                }
            } else {
                saveLocalState();
            }
        };

        window.clearAllVotes = async function() {
            showModal("표결 투표 청소", "모든 의원의 찬성/반대/기권 선택 값을 초기화하고 재투표를 하도록 설정하시겠습니까?", "info", [
                {
                    text: '예, 초기화합니다',
                    class: 'px-4 py-2 bg-orange-500 hover:bg-orange-400 text-slate-950 font-bold rounded-lg text-sm transition-all',
                    onClick: async () => {
                        if (db) {
                            try {
                                const batch = writeBatch(db);
                                participants.forEach(p => {
                                    batch.update(getParticipantDocRef(p.id), { vote: "" });
                                });
                                await batch.commit();
                            } catch (e) {
                                console.error("Cloud batch clean failed", e);
                            }
                        } else {
                            participants.forEach(p => p.vote = "");
                            saveLocalParticipants();
                        }
                        showModal("초기화 완료", "모든 의원의 표결 데이터가 깔끔히 리셋되었습니다.", "success");
                    }
                },
                {
                    text: '취소',
                    class: 'px-4 py-2 bg-slate-800 hover:bg-slate-700 text-white rounded-lg text-sm transition-all'
                }
            ]);
        };

        window.resetFullAssembly = async function() {
            showModal("전체 초기화 경고", "현재 가입된 모든 의원 명단과 투표 기록을 지우고 의회를 새로 시작하시겠습니까? (QR접속 학생들 모두 튕기게 됨)", "error", [
                {
                    text: '전체 강제 리셋',
                    class: 'px-4 py-2 bg-rose-600 hover:bg-rose-500 text-white font-bold rounded-lg text-sm transition-all',
                    onClick: async () => {
                        state.isLocked = false;
                        state.registeredCount = 0;
                        state.votingActive = false;

                        if (db) {
                            try {
                                await updateDoc(getStateDocRef(), {
                                    isLocked: false,
                                    registeredCount: 0,
                                    votingActive: false
                                });
                                const batch = writeBatch(db);
                                participants.forEach(p => {
                                    batch.delete(getParticipantDocRef(p.id));
                                });
                                await batch.commit();
                            } catch (e) {
                                console.error("Cloud bulk purge failed", e);
                            }
                        } else {
                            participants = [];
                            saveLocalParticipants();
                            saveLocalState();
                        }
                        sessionStorage.removeItem('assembly_member_session');
                        myInfo = null;
                        showModal("전체 리셋 성공", "국회 시스템이 완전 리셋되었습니다. 이제 학생들이 새롭게 입장할 수 있습니다.", "success");
                    }
                },
                {
                    text: '취소',
                    class: 'px-4 py-2 bg-slate-800 hover:bg-slate-700 text-white rounded-lg text-sm transition-all'
                }
            ]);
        };

        window.copyAppUrl = function() {
            const urlText = window.location.href;
            const tempInput = document.createElement("input");
            tempInput.value = urlText;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand('copy'); // Standard clipboard copy fallback
            document.body.removeChild(tempInput);
            showModal("주소 복사 완료", "학생들에게 전송할 모의의회 도메인 주소가 클립보드에 안전하게 저장되었습니다.", "success");
        };

        // 대시보드 전용 모드 토글 함수
        window.setDashboardOnlyMode = function(flag) {
            isDashboardOnlyMode = flag;
            const controlsRow = document.getElementById('admin-controls-row');
            const exitBtn = document.getElementById('btn-exit-dashboard');
            
            if (isDashboardOnlyMode) {
                // 제어판 숨김 & 대시보드 집중 모드 진입
                controlsRow.classList.add('hidden');
                exitBtn.classList.remove('hidden');
                showModal("대시보드 모드 활성화", "제어 패널들이 깨끗하게 숨겨졌습니다. 이제 대형 스크린에 이 화면을 전체화면으로 가득 채워 송출하실 수 있습니다.", "success");
            } else {
                // 제어판 다시 표시
                controlsRow.classList.remove('hidden');
                exitBtn.classList.add('hidden');
            }
            renderApp();
        };

        // 8. Visual Scoreboard & Interface Renderer
        function renderApp() {
            // Check session storage first for persistency
            const savedSession = sessionStorage.getItem('assembly_member_session');
            if (savedSession && !myInfo) {
                myInfo = JSON.parse(savedSession);
            }

            // 의원 권한이 살아있는 상태에서 실시간으로 명단 검증을 수행합니다.
            if (myInfo) {
                const stillExist = participants.some(p => p.id === myInfo.id);
                if (!stillExist) {
                    // 의장 또는 관리자가 전체 의원 명단을 강제 초기화한 경우 즉시 로그아웃 처리
                    sessionStorage.removeItem('assembly_member_session');
                    myInfo = null;
                    showModal("의원 등록 해제", "의장 또는 관리자가 모의국회 의원 명단을 전체 초기화하였습니다. 새로 가입해 주십시오.", "error");
                } else {
                    // 최신 데이터(예: 투표값 초기화 등)와 세션 정보를 부드럽게 동기화
                    const selfRecord = participants.find(p => p.id === myInfo.id);
                    if (selfRecord) {
                        myInfo = selfRecord;
                        sessionStorage.setItem('assembly_member_session', JSON.stringify(myInfo));
                    }
                }
            }

            // --- 8A. RENDERING TAB HIGHLIGHTS & ROLES ---
            const tabVoter = document.getElementById('tab-voter');
            const tabScoreboard = document.getElementById('tab-scoreboard');
            const viewVoterSection = document.getElementById('view-voter');
            const viewScoreboardSection = document.getElementById('view-scoreboard');

            if (activeRole === 'admin') {
                tabVoter.className = "px-4 py-1.5 rounded-md text-sm font-bold transition-all text-gray-400 hover:text-white";
                tabScoreboard.className = "px-4 py-1.5 rounded-md text-sm font-bold transition-all bg-orange-500 text-slate-950 shadow";
                viewVoterSection.classList.add('hidden');
                viewScoreboardSection.classList.remove('hidden');
            } else {
                tabVoter.className = "px-4 py-1.5 rounded-md text-sm font-bold transition-all bg-orange-500 text-slate-950 shadow";
                tabScoreboard.className = "px-4 py-1.5 rounded-md text-sm font-bold transition-all text-gray-400 hover:text-white";
                viewVoterSection.classList.remove('hidden');
                viewScoreboardSection.classList.add('hidden');
            }

            // --- 8B. RENDERING VOTER INTERFACE ---
            const voterLoginCard = document.getElementById('voter-login-card');
            const voterPanelCard = document.getElementById('voter-panel-card');
            
            if (!myInfo) {
                voterLoginCard.classList.remove('hidden');
                voterPanelCard.classList.add('hidden');
            } else {
                voterLoginCard.classList.add('hidden');
                voterPanelCard.classList.remove('hidden');

                document.getElementById('voter-info-id').textContent = `[${myInfo.studentId}]`;
                document.getElementById('voter-info-name').textContent = myInfo.name;
                document.getElementById('voter-bill-title').textContent = state.billTitle;

                const statusClosed = document.getElementById('voter-status-closed');
                const statusOpen = document.getElementById('voter-status-open');
                
                if (state.votingActive) {
                    statusClosed.classList.add('hidden');
                    statusOpen.classList.remove('hidden');

                    // Highlight dynamic selected vote buttons
                    const btnPro = document.getElementById('btn-vote-pro');
                    const btnCon = document.getElementById('btn-vote-con');
                    const btnAbs = document.getElementById('btn-vote-abstain');

                    const chkPro = document.getElementById('check-pro');
                    const chkCon = document.getElementById('check-con');
                    const chkAbs = document.getElementById('check-abstain');

                    // Reset styling
                    btnPro.className = "w-full flex items-center justify-between p-4 bg-emerald-950/20 border border-emerald-900/40 hover:bg-emerald-900/30 text-emerald-400 rounded-xl font-bold transition-all transform active:scale-95";
                    btnCon.className = "w-full flex items-center justify-between p-4 bg-rose-950/20 border border-rose-900/40 hover:bg-rose-900/30 text-rose-400 rounded-xl font-bold transition-all transform active:scale-95";
                    btnAbs.className = "w-full flex items-center justify-between p-4 bg-amber-950/20 border border-amber-900/40 hover:bg-amber-900/30 text-amber-400 rounded-xl font-bold transition-all transform active:scale-95";

                    chkPro.className = "fa-regular fa-circle text-gray-700 text-2xl";
                    chkCon.className = "fa-regular fa-circle text-gray-700 text-2xl";
                    chkAbs.className = "fa-regular fa-circle text-gray-700 text-2xl";

                    const badgeAlert = document.getElementById('voter-selected-alert');
                    const badgeText = document.getElementById('my-vote-badge');

                    if (myInfo.vote) {
                        badgeAlert.classList.remove('hidden');
                        badgeText.textContent = myInfo.vote;
                        
                        if (myInfo.vote === '찬성') {
                            btnPro.className = "w-full flex items-center justify-between p-4 bg-emerald-500 text-slate-950 rounded-xl font-black transition-all ring-4 ring-emerald-400/50";
                            chkPro.className = "fa-solid fa-circle-check text-2xl text-slate-950";
                            badgeText.className = "font-black text-emerald-400 px-2 py-0.5 rounded ml-1 bg-emerald-950 border border-emerald-800/50";
                        } else if (myInfo.vote === '반대') {
                            btnCon.className = "w-full flex items-center justify-between p-4 bg-rose-500 text-slate-950 rounded-xl font-black transition-all ring-4 ring-rose-400/50";
                            chkCon.className = "fa-solid fa-circle-xmark text-2xl text-slate-950";
                            badgeText.className = "font-black text-rose-400 px-2 py-0.5 rounded ml-1 bg-rose-950 border border-rose-800/50";
                        } else if (myInfo.vote === '기권') {
                            btnAbs.className = "w-full flex items-center justify-between p-4 bg-amber-400 text-slate-950 rounded-xl font-black transition-all ring-4 ring-amber-300/50";
                            chkAbs.className = "fa-solid fa-circle-minus text-2xl text-slate-950";
                            badgeText.className = "font-black text-amber-400 px-2 py-0.5 rounded ml-1 bg-amber-950 border border-amber-800/50";
                        }
                    } else {
                        badgeAlert.classList.add('hidden');
                    }
                } else {
                    statusClosed.classList.remove('hidden');
                    statusOpen.classList.add('hidden');
                }
            }

            // --- 8C. RENDERING MAIN SCOREBOARD & ADMIN PANELS ---
            document.getElementById('board-bill-title').textContent = state.billTitle;
            document.getElementById('admin-input-bill').value = state.billTitle;

            // Compute statistics
            const totalPresent = participants.length;
            const proVotes = participants.filter(p => p.vote === '찬성');
            const conVotes = participants.filter(p => p.vote === '반대');
            const absVotes = participants.filter(p => p.vote === '기권');
            const waitingVotes = participants.filter(p => !p.vote);

            // Compute locked registered count logic
            const currentRegistered = state.isLocked ? state.registeredCount : totalPresent;

            document.getElementById('stat-registered').innerHTML = `${currentRegistered} <span class="text-lg font-normal text-gray-500">인</span>`;
            document.getElementById('stat-present').innerHTML = `${totalPresent} <span class="text-lg font-normal text-gray-500">인</span>`;
            document.getElementById('stat-pro').innerHTML = `${proVotes.length} <span class="text-lg font-normal text-emerald-600">인</span>`;
            document.getElementById('stat-con').innerHTML = `${conVotes.length} <span class="text-lg font-normal text-rose-600">인</span>`;
            document.getElementById('stat-abstain').innerHTML = `${absVotes.length} <span class="text-lg font-normal text-amber-600">인</span>`;

            // State badges in main board
            const statusBadge = document.getElementById('board-status-badge');
            if (state.votingActive) {
                statusBadge.className = "px-3 py-1 bg-emerald-950/80 text-emerald-400 border border-emerald-800/50 rounded-full text-xs font-bold flex items-center gap-1.5 animate-pulse";
                statusBadge.innerHTML = '<span class="inline-block w-2.5 h-2.5 rounded-full bg-emerald-400"></span> 실시간 투표 진행 중';
                document.getElementById('admin-vote-text').textContent = "투표 종료 선언";
                document.getElementById('admin-btn-vote').className = "p-3 bg-rose-950/40 border border-rose-800/40 hover:bg-rose-950 text-rose-400 rounded-xl text-xs sm:text-sm font-bold flex flex-col items-center justify-center gap-1.5 transition-all cursor-pointer";
                document.getElementById('admin-btn-vote').querySelector('i').className = "fa-solid fa-stop text-lg";
            } else {
                statusBadge.className = "px-3 py-1 bg-red-950/50 text-red-400 border border-red-800/50 rounded-full text-xs font-bold flex items-center gap-1.5";
                statusBadge.innerHTML = '<span class="inline-block w-2 h-2 rounded-full bg-red-500"></span> 투표 마감 상태';
                document.getElementById('admin-vote-text').textContent = "투표 개시 선언";
                document.getElementById('admin-btn-vote').className = "p-3 bg-emerald-950/40 border border-emerald-800/40 hover:bg-emerald-950 text-emerald-400 rounded-xl text-xs sm:text-sm font-bold flex flex-col items-center justify-center gap-1.5 transition-all cursor-pointer";
                document.getElementById('admin-btn-vote').querySelector('i').className = "fa-solid fa-play text-lg";
            }

            const lockBadge = document.getElementById('board-lock-badge');
            const adminLockBtn = document.getElementById('admin-btn-lock');
            const adminLockText = document.getElementById('admin-lock-text');

            if (state.isLocked) {
                lockBadge.className = "px-3 py-1 bg-indigo-950/80 text-indigo-400 border border-indigo-800/50 rounded-full text-xs font-bold flex items-center gap-1.5";
                lockBadge.innerHTML = `<i class="fa-solid fa-lock text-xs"></i> 재적 인원 확정 (${state.registeredCount}인)`;
                adminLockText.textContent = "재적 인원 수정/해제";
                adminLockBtn.className = "p-3 bg-amber-950/40 border border-amber-900/40 hover:bg-amber-950 text-amber-400 rounded-xl text-xs sm:text-sm font-bold flex flex-col items-center justify-center gap-1.5 transition-all cursor-pointer";
                adminLockBtn.querySelector('i').className = "fa-solid fa-lock-open text-lg";
            } else {
                lockBadge.className = "px-3 py-1 bg-slate-900 text-gray-500 border border-slate-700 rounded-full text-xs font-bold flex items-center gap-1.5";
                lockBadge.innerHTML = `<i class="fa-solid fa-unlock text-xs"></i> 재적 인원 미확정`;
                adminLockText.textContent = "현재 재석 인원으로 재적 확정";
                adminLockBtn.className = "p-3 bg-indigo-950/40 border border-indigo-800/40 hover:bg-indigo-950 text-indigo-400 rounded-xl text-xs sm:text-sm font-bold flex flex-col items-center justify-center gap-1.5 transition-all cursor-pointer";
                adminLockBtn.querySelector('i').className = "fa-solid fa-users text-lg";
            }

            // --- 8D. DYNAMIC HEIGHT EXPANSION FOR DASHBOARD MODE ---
            const scoreboardHeader = document.getElementById('scoreboard-header-container');
            const logoText = document.getElementById('board-logo-text');
            const billTitleText = document.getElementById('board-bill-title');
            const statsGrid = document.getElementById('scoreboard-stats-grid');
            const listsGrid = document.getElementById('scoreboard-lists-grid');

            const listProEl = document.getElementById('list-pro');
            const listConEl = document.getElementById('list-con');
            const listAbsEl = document.getElementById('list-abstain');
            const listWaitEl = document.getElementById('list-waiting');

            const boxPro = document.getElementById('box-pro');
            const boxCon = document.getElementById('box-con');
            const boxAbs = document.getElementById('box-abstain');

            if (isDashboardOnlyMode) {
                // 대시보드 모드일 때 스페이스 최대 사용 극대화
                scoreboardHeader.className = "bg-slate-950 border-4 border-slate-700 rounded-xl shadow-2xl p-6 sm:p-8 overflow-hidden transition-all duration-300";
                logoText.className = "text-2xl md:text-4xl font-black text-white tracking-widest flex items-center gap-2 transition-all duration-300";
                billTitleText.className = "text-2xl sm:text-4xl font-black text-orange-400 px-4 py-2.5 tracking-wide leading-relaxed transition-all duration-300";
                
                // 통계 박스 높이 및 여백 조정
                statsGrid.className = "grid grid-cols-2 md:grid-cols-5 gap-4 mb-8 transition-all duration-300";
                listsGrid.className = "grid grid-cols-1 lg:grid-cols-3 gap-6 transition-all duration-300";

                // 개별 투표인원 박스 높이 최대 확장
                boxPro.className = "bg-slate-900 border border-emerald-950 rounded-xl p-5 flex flex-col min-h-[350px] transition-all duration-300";
                boxCon.className = "bg-slate-900 border border-rose-950 rounded-xl p-5 flex flex-col min-h-[350px] transition-all duration-300";
                boxAbs.className = "bg-slate-900 border border-amber-950 rounded-xl p-5 flex flex-col min-h-[350px] transition-all duration-300";

                // 텍스트 크기 확대 반영을 위한 내부 스크롤 최대 높이 가변 조정
                listProEl.className = "flex-grow overflow-y-auto max-h-[550px] grid grid-cols-2 gap-2.5 text-base text-emerald-300 transition-all duration-300";
                listConEl.className = "flex-grow overflow-y-auto max-h-[550px] grid grid-cols-2 gap-2.5 text-base text-rose-300 transition-all duration-300";
                listAbsEl.className = "flex-grow overflow-y-auto max-h-[550px] grid grid-cols-2 gap-2.5 text-base text-amber-300 transition-all duration-300";
            } else {
                // 일반 제어반 모드일 때 기본 크기
                scoreboardHeader.className = "bg-slate-950 border-4 border-slate-800 rounded-xl shadow-2xl p-4 sm:p-6 overflow-hidden transition-all duration-300";
                logoText.className = "text-xl md:text-2xl font-black text-white tracking-widest flex items-center gap-2 transition-all duration-300";
                billTitleText.className = "text-xl sm:text-2xl font-black text-orange-400 px-4 py-1 tracking-wide leading-relaxed transition-all duration-300";
                
                statsGrid.className = "grid grid-cols-2 md:grid-cols-5 gap-3 mb-6 transition-all duration-300";
                listsGrid.className = "grid grid-cols-1 lg:grid-cols-3 gap-4 transition-all duration-300";

                boxPro.className = "bg-slate-900 border border-emerald-950 rounded-xl p-4 flex flex-col min-h-[250px] transition-all duration-300";
                boxCon.className = "bg-slate-900 border border-rose-950 rounded-xl p-4 flex flex-col min-h-[250px] transition-all duration-300";
                boxAbs.className = "bg-slate-900 border border-amber-950 rounded-xl p-4 flex flex-col min-h-[250px] transition-all duration-300";

                listProEl.className = "flex-grow overflow-y-auto max-h-[300px] grid grid-cols-2 gap-2 text-sm text-emerald-300 transition-all duration-300";
                listConEl.className = "flex-grow overflow-y-auto max-h-[300px] grid grid-cols-2 gap-2 text-sm text-rose-300 transition-all duration-300";
                listAbsEl.className = "flex-grow overflow-y-auto max-h-[300px] grid grid-cols-2 gap-2 text-sm text-amber-300 transition-all duration-300";
            }

            // 찬성 의원 명단 디테일 렌더
            document.getElementById('badge-pro-count').textContent = `${proVotes.length}명`;
            document.getElementById('badge-con-count').textContent = `${conVotes.length}명`;
            document.getElementById('badge-abstain-count').textContent = `${absVotes.length}명`;
            document.getElementById('badge-waiting-count').textContent = `${waitingVotes.length}명`;

            // 찬성
            if (proVotes.length === 0) {
                listProEl.innerHTML = '<div class="col-span-2 text-center text-gray-600 py-12">찬성 투표자가 없습니다.</div>';
            } else {
                listProEl.innerHTML = proVotes.map(p => `
                    <div class="bg-emerald-950/10 border border-emerald-900/20 px-3 py-2.5 rounded-lg flex items-center justify-between gap-2 text-emerald-400">
                        <span class="font-bold text-base sm:text-lg">${p.name}</span>
                        <span class="text-[10px] sm:text-xs bg-emerald-500/10 border border-emerald-500/30 px-1.5 py-0.5 rounded text-emerald-400/85 font-mono">${p.studentId}</span>
                    </div>
                `).join('');
            }

            // 반대
            if (conVotes.length === 0) {
                listConEl.innerHTML = '<div class="col-span-2 text-center text-gray-600 py-12">반대 투표자가 없습니다.</div>';
            } else {
                listConEl.innerHTML = conVotes.map(p => `
                    <div class="bg-rose-950/10 border border-rose-900/20 px-3 py-2.5 rounded-lg flex items-center justify-between gap-2 text-rose-400">
                        <span class="font-bold text-base sm:text-lg">${p.name}</span>
                        <span class="text-[10px] sm:text-xs bg-rose-500/10 border border-rose-500/30 px-1.5 py-0.5 rounded text-rose-400/85 font-mono">${p.studentId}</span>
                    </div>
                `).join('');
            }

            // 기권
            if (absVotes.length === 0) {
                listAbsEl.innerHTML = '<div class="col-span-2 text-center text-gray-600 py-12">기권 투표자가 없습니다.</div>';
            } else {
                listAbsEl.innerHTML = absVotes.map(p => `
                    <div class="bg-amber-950/10 border border-amber-900/20 px-3 py-2.5 rounded-lg flex items-center justify-between gap-2 text-amber-400">
                        <span class="font-bold text-base sm:text-lg">${p.name}</span>
                        <span class="text-[10px] sm:text-xs bg-amber-500/10 border border-amber-500/30 px-1.5 py-0.5 rounded text-amber-400/85 font-mono">${p.studentId}</span>
                    </div>
                `).join('');
            }

            // 미투표 대기 인원
            if (waitingVotes.length === 0) {
                listWaitEl.innerHTML = '<div class="text-center text-gray-600 py-4 w-full">미투표 대기 의원이 없습니다.</div>';
            } else {
                listWaitEl.innerHTML = waitingVotes.map(p => `
                    <div class="bg-slate-950 border border-gray-800 px-3 py-2 rounded-lg flex items-center gap-1.5 text-gray-400 text-xs">
                        <span class="inline-block w-2.5 h-2.5 rounded-full bg-slate-600 animate-pulse"></span>
                        <span class="font-bold text-sm text-gray-200">${p.name}</span>
                        <span class="text-[10px] text-gray-600 font-mono">${p.studentId}</span>
                    </div>
                `).join('');
            }
        }

        // 9. Programmatic Event Bindings
        function setupEventListeners() {
            // Voter & Admin mode tabs
            document.getElementById('tab-voter').addEventListener('click', () => switchView('voter'));
            document.getElementById('tab-scoreboard').addEventListener('click', () => switchView('scoreboard'));
            
            // Password Modal controls
            document.getElementById('btn-password-back').addEventListener('click', () => closePasswordModal());
            document.getElementById('btn-password-submit').addEventListener('click', () => verifyAdminPassword());
            
            // Student Login / Logout Form
            document.getElementById('voter-login-form').addEventListener('submit', (e) => registerVoter(e));
            document.getElementById('btn-voter-logout').addEventListener('click', () => logoutVoter());

            // Casting Votes
            document.getElementById('btn-vote-pro').addEventListener('click', () => castVote('찬성'));
            document.getElementById('btn-vote-con').addEventListener('click', () => castVote('반대'));
            document.getElementById('btn-vote-abstain').addEventListener('click', () => castVote('기권'));

            // Admin Control Panel buttons
            document.getElementById('btn-admin-bill-update').addEventListener('click', () => updateBillTitle());
            document.getElementById('admin-btn-lock').addEventListener('click', () => toggleLockRegistered());
            document.getElementById('admin-btn-vote').addEventListener('click', () => toggleVotingActive());
            document.getElementById('btn-admin-clear-votes').addEventListener('click', () => clearAllVotes());
            document.getElementById('btn-admin-reset-full').addEventListener('click', () => resetFullAssembly());
            
            // Dashboard toggle buttons
            document.getElementById('btn-enter-dashboard').addEventListener('click', () => setDashboardOnlyMode(true));
            document.getElementById('btn-exit-dashboard').addEventListener('click', () => setDashboardOnlyMode(false));

            // Information modal controls
            document.getElementById('cloud-info-btn').addEventListener('click', () => toggleCloudInfo());
            document.getElementById('btn-cloud-modal-close').addEventListener('click', () => toggleCloudInfo());
            document.getElementById('btn-cloud-modal-ok').addEventListener('click', () => toggleCloudInfo());

            // Footer admin trigger link
            document.getElementById('btn-footer-admin-link').addEventListener('click', () => switchView('scoreboard'));
        }

        // --- 10. INITIALIZE TRIGGER ---
        window.onload = function() {
            initializeDatabase();
            setupEventListeners();
        };

    </script>
</body>
</html>
