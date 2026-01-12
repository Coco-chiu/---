<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>神外之巔 - 美聲饗宴邀請函</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;500;900&display=swap');
        
        body {
            background-color: #020617;
            color: #f8fafc;
            font-family: 'Noto Sans TC', sans-serif;
            margin: 0;
            padding: 0;
            min-height: 100vh;
            min-height: 100dvh;
            /* 適配 iOS 安全區域 */
            padding-top: env(safe-area-inset-top);
            padding-bottom: env(safe-area-inset-bottom);
        }

        .neon-border {
            box-shadow: 0 0 15px #22d3ee, inset 0 0 10px #0891b2;
            border: 2px solid #22d3ee;
        }

        .brain-glow {
            filter: drop-shadow(0 0 12px #22d3ee);
            animation: pulse 3s infinite;
        }

        @keyframes pulse {
            0%, 100% { opacity: 0.8; transform: scale(1); }
            50% { opacity: 1; transform: scale(1.05); }
        }

        .gradient-text {
            background: linear-gradient(90deg, #22d3ee, #818cf8, #f472b6);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .card-bg {
            background: radial-gradient(circle at top right, #1e1b4b, #020617);
        }

        .neuron-line {
            position: fixed; /* 固定背景 */
            background: linear-gradient(90deg, transparent, #22d3ee, transparent);
            height: 1px;
            width: 100%;
            opacity: 0.1;
            pointer-events: none;
            z-index: -1;
        }

        .ai-panel {
            background: rgba(15, 23, 42, 0.8);
            border: 1px solid rgba(34, 211, 238, 0.3);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
        }

        .loading-dots:after {
            content: '.';
            animation: dots 1.5s steps(5, end) infinite;
        }

        @keyframes dots {
            0%, 20% { content: '.'; }
            40% { content: '..'; }
            60% { content: '...'; }
            80%, 100% { content: ''; }
        }

        /* 滾動容器優化 */
        .main-container {
            width: 100%;
            display: flex;
            justify-content: center;
            align-items: flex-start;
            padding: 24px 16px;
            box-sizing: border-box;
        }
        
        @media (min-height: 850px) {
            .main-container {
                align-items: center; /* 螢幕夠高才垂直居中 */
            }
        }
    </style>
</head>
<body>

    <!-- 固定背景裝飾 -->
    <div class="neuron-line" style="top: 15%; transform: rotate(15deg);"></div>
    <div class="neuron-line" style="top: 45%; transform: rotate(-8deg);"></div>
    <div class="neuron-line" style="top: 75%; transform: rotate(12deg);"></div>

    <div class="main-container min-h-screen">
        <!-- 卡片寬度在手機端設為 92%，並設最大寬度為 md (448px) -->
        <div class="w-[92%] max-w-md card-bg neon-border rounded-[2.5rem] p-6 sm:p-10 relative overflow-hidden animate__animated animate__fadeIn">
            
            <!-- 背景裝飾圖標 -->
            <div class="absolute -top-12 -right-12 opacity-10 pointer-events-none">
                <svg width="220" height="220" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1" stroke-linecap="round" stroke-linejoin="round" class="text-cyan-400"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"></path></svg>
            </div>

            <!-- 標題區塊 -->
            <div class="text-center mb-6 sm:mb-8">
                <div class="mb-4 flex justify-center">
                    <div class="brain-glow">
                        <svg width="70" height="70" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="sm:w-[90px] sm:h-[90px]">
                            <path d="M9.5 2C7.01472 2 5 4.01472 5 6.5C5 7.37537 5.2515 8.19208 5.6875 8.875C4.06733 9.68412 3 11.3636 3 13.25C3 15.6133 4.67384 17.5843 6.90625 18.0625C7.39126 19.7424 8.94827 21 10.8125 21C11.5312 21 12.2031 20.803 12.7812 20.4688C13.5604 21.3996 14.7111 22 16 22C18.2091 22 20 20.2091 20 18C20 17.7422 19.9751 17.4907 19.9277 17.248C20.5759 16.538 21 15.5902 21 14.5C21 12.5181 19.7391 10.8258 17.9688 10.1562C17.9893 9.94071 18 9.72149 18 9.5C18 7.01472 15.9853 5 13.5 5C13.1601 5 12.8315 5.03741 12.5156 5.10938C11.751 3.28424 9.94192 2 7.8125 2L9.5 2Z" fill="#22d3ee" fill-opacity="0.3" stroke="#22d3ee" stroke-width="1.5"/>
                            <circle cx="12" cy="12" r="3" fill="#ec4899" class="animate-pulse"/>
                            <path d="M14 7L17 6V9" stroke="white" stroke-width="1.5" stroke-linecap="round"/>
                        </svg>
                    </div>
                </div>
                <p class="text-cyan-400 font-black tracking-[0.2em] text-[9px] sm:text-[10px] mb-2 opacity-80 uppercase tracking-widest">Exclusive Invitation</p>
                <h1 class="text-2xl sm:text-4xl font-black mb-3 sm:mb-4 gradient-text tracking-tighter">美聲突觸重組</h1>
                <div class="h-1 w-20 bg-gradient-to-r from-cyan-500 via-purple-500 to-pink-500 mx-auto rounded-full"></div>
            </div>

            <!-- 活動詳情 -->
            <div class="space-y-5 sm:space-y-6">
                <div class="text-center px-2">
                    <p class="text-slate-300 leading-relaxed text-[13px] sm:text-sm">
                        致 <span class="text-white font-bold border-b border-cyan-500/50 pb-0.5">神外帥哥美女</span>：<br><br>
                        脫下白袍，關閉螢幕。今晚不評估 GCS，<br>
                        唯一需要釋放的，是您的歌聲。
                    </p>
                </div>

                <div class="grid grid-cols-1 gap-3 sm:gap-4">
                    <div class="flex items-center space-x-4 bg-slate-900/40 p-3 sm:p-4 rounded-2xl border border-slate-800">
                        <div class="text-cyan-400 shrink-0">
                            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"></path><circle cx="12" cy="10" r="3"></circle></svg>
                        </div>
                        <div class="min-w-0">
                            <p class="text-[9px] text-slate-500 font-bold uppercase tracking-widest">地點 / Location</p>
                            <p class="text-sm sm:text-md font-bold truncate text-white">新竹凱悅酒店</p>
                        </div>
                    </div>

                    <div class="flex items-center space-x-4 bg-slate-900/40 p-3 sm:p-4 rounded-2xl border border-slate-800">
                        <div class="text-pink-500 shrink-0">
                            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect><line x1="16" y1="2" x2="16" y2="6"></line><line x1="8" y1="2" x2="8" y2="6"></line><line x1="3" y1="10" x2="21" y2="10"></line></svg>
                        </div>
                        <div class="min-w-0">
                            <p class="text-[9px] text-slate-500 font-bold uppercase tracking-widest">時間 / Time</p>
                            <p class="text-sm sm:text-md font-bold text-white">2026.01.22 <span class="text-pink-500 font-black ml-1 text-sm sm:text-base">18:00</span></p>
                        </div>
                    </div>

                    <div class="flex items-center space-x-4 bg-yellow-500/10 p-3 sm:p-4 rounded-2xl border border-yellow-500/30">
                        <div class="text-yellow-500 shrink-0">
                            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 1a3 3 0 0 0-3 3v8a3 3 0 0 0 6 0V4a3 3 0 0 0-3-3z"></path><path d="M19 10v2a7 7 0 0 1-14 0v-2"></path><line x1="12" y1="19" x2="12" y2="23"></line><line x1="8" y1="23" x2="16" y2="23"></line></svg>
                        </div>
                        <div class="min-w-0">
                            <p class="text-[9px] text-yellow-600 font-bold uppercase tracking-widest">備註 / Note</p>
                            <p class="text-sm sm:text-md font-bold text-yellow-400">準時開唱，絕不 Delay</p>
                        </div>
                    </div>
                </div>

                <!-- ✨ AI 互動區域 -->
                <div class="mt-6 sm:mt-8 pt-6 border-t border-slate-800">
                    <p class="text-[10px] text-cyan-400 font-bold text-center uppercase tracking-[0.2em] mb-4">✨ AI 派對臨床診斷助理 ✨</p>
                    <div class="flex flex-col sm:flex-row gap-2 mb-4">
                        <input type="text" id="moodInput" placeholder="輸入目前心情 (例: 開完大刀)" 
                               class="flex-1 bg-slate-900 border border-slate-700 rounded-xl px-4 py-2.5 text-xs text-white focus:outline-none focus:border-cyan-500 transition-all">
                        <button onclick="askAI()" id="aiBtn" class="bg-cyan-600 hover:bg-cyan-500 text-white font-bold py-2.5 px-4 rounded-xl text-xs transition-transform active:scale-95 shadow-lg shadow-cyan-900/30">
                            診斷
                        </button>
                    </div>

                    <div id="aiResponse" class="hidden ai-panel p-4 rounded-2xl border border-slate-700 animate__animated animate__fadeIn">
                        <div id="loading" class="text-center py-2 text-cyan-500 text-xs italic">
                            <span class="loading-dots">正在掃描神經元</span>
                        </div>
                        <div id="result" class="hidden space-y-3">
                            <div class="border-l-2 border-pink-500 pl-3">
                                <span class="text-pink-500 font-bold text-[10px] uppercase block mb-1">處方歌單：</span>
                                <p id="songRes" class="text-[11px] sm:text-xs text-slate-200 leading-relaxed"></p>
                            </div>
                            <div class="border-l-2 border-cyan-500 pl-3">
                                <span class="text-cyan-400 font-bold text-[10px] uppercase block mb-1">開場致詞：</span>
                                <p id="toastRes" class="text-[11px] sm:text-xs text-slate-300 italic leading-relaxed"></p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="text-center pt-2">
                    <div class="inline-block px-4 py-1.5 rounded-full border border-slate-700 bg-slate-800/30">
                        <p class="text-[9px] sm:text-[10px] font-medium text-slate-500 italic uppercase">
                            "Tonight, we don't treat cases, we treat keys."
                        </p>
                    </div>
                </div>
            </div>

            <!-- 底部裝飾線 -->
            <div class="absolute bottom-0 left-0 w-full h-1 bg-gradient-to-r from-transparent via-cyan-500 to-transparent opacity-50"></div>
        </div>
    </div>

    <script>
        // API Key
        const apiKey = "AIzaSyB7DL1tmoCxzRogSh0GOuUT2IY-yv_NTrY"; 

        async function askAI() {
            const moodInput = document.getElementById('moodInput');
            const mood = moodInput.value.trim();
            if (!mood) return;

            const btn = document.getElementById('aiBtn');
            const resBox = document.getElementById('aiResponse');
            const loading = document.getElementById('loading');
            const result = document.getElementById('result');

            btn.disabled = true;
            resBox.classList.remove('hidden');
            loading.classList.remove('hidden');
            result.classList.add('hidden');

            const sysPrompt = "你是一位幽默的神經外科派對顧問。請根據使用者的心情，提供一首適合在 KTV 唱的歌（包含歌名和推薦理由，理由要跟神經外科梗相關），以及一段簡短有趣的醫學梗開場致詞。請用繁體中文回答。";
            const userPrompt = `我的心情：${mood}`;

            try {
                const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [{ parts: [{ text: userPrompt }] }],
                        systemInstruction: { parts: [{ text: sysPrompt }] },
                        generationConfig: {
                            responseMimeType: "application/json",
                            responseSchema: {
                                type: "OBJECT",
                                properties: {
                                    song: { type: "STRING" },
                                    toast: { type: "STRING" }
                                }
                            }
                        }
                    })
                });

                if (!response.ok) throw new Error();

                const data = await response.json();
                const aiData = JSON.parse(data.candidates[0].content.parts[0].text);

                document.getElementById('songRes').innerText = aiData.song;
                document.getElementById('toastRes').innerText = aiData.toast;

                loading.classList.add('hidden');
                result.classList.remove('hidden');
            } catch (error) {
                document.getElementById('songRes').innerText = "連線失敗，請檢查網路狀態或金鑰有效性。";
                loading.classList.add('hidden');
                result.classList.remove('hidden');
            } finally {
                btn.disabled = false;
            }
        }

        document.getElementById('moodInput').addEventListener('keypress', function (e) {
            if (e.key === 'Enter') {
                askAI();
            }
        });
    </script>

</body>
</html>
