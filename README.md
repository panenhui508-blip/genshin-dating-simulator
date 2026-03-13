# genshin-dating-simulator
Genshin Impact Dating Simulator / 原神男角色恋爱模拟器
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>原神男角色恋爱模拟器</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Microsoft YaHei', Arial, sans-serif;
            background: linear-gradient(135deg, #FFF9E6 0%, #FFE6F0 50%, #E6F3FF 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
            overflow: hidden;
        }

        .container {
            text-align: center;
            max-width: 900px;
            width: 100%;
        }

        .title {
            font-size: 3.5em;
            color: #FF6B9D;
            text-shadow: 2px 2px 4px rgba(255, 107, 157, 0.3);
            margin-bottom: 20px;
            font-weight: bold;
            letter-spacing: 2px;
        }

        .subtitle {
            font-size: 1.5em;
            color: #C994CC;
            margin-bottom: 40px;
        }

        .character-select {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 20px;
            margin-bottom: 40px;
        }

        .character-btn {
            padding: 20px;
            background: linear-gradient(135deg, #FFB6D9 0%, #FFC7E0 100%);
            border: 3px solid #FF6B9D;
            border-radius: 15px;
            font-size: 1.2em;
            color: #fff;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 8px rgba(255, 107, 157, 0.3);
            font-weight: bold;
        }

        .character-btn:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 16px rgba(255, 107, 157, 0.5);
            background: linear-gradient(135deg, #FF9BCF 0%, #FFB6D9 100%);
        }

        .character-btn:active {
            transform: translateY(-2px);
        }

        /* 模态框样式 */
        .modal {
            display: none;
            position: fixed;
            z-index: 1000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.4);
            animation: fadeIn 0.3s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .modal-content {
            background: linear-gradient(135deg, #FFF5E6 0%, #FFE6F5 100%);
            margin: auto;
            padding: 40px;
            border: 4px solid #FF6B9D;
            border-radius: 20px;
            max-width: 600px;
            width: 90%;
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
            animation: slideIn 0.4s ease;
        }

        @keyframes slideIn {
            from {
                transform: translate(-50%, -60%);
                opacity: 0;
            }
            to {
                transform: translate(-50%, -50%);
                opacity: 1;
            }
        }

        .modal-content h2 {
            font-size: 1.8em;
            color: #FF6B9D;
            margin-bottom: 20px;
        }

        .modal-content p {
            font-size: 1.1em;
            color: #333;
            margin-bottom: 20px;
            line-height: 1.6;
        }

        .character-image {
            width: 150px;
            height: 200px;
            margin: 20px auto;
            background: linear-gradient(135deg, #FFD6E8 0%, #E6F3FF 100%);
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 4em;
            border: 3px solid #FF6B9D;
        }

        .choices {
            display: flex;
            flex-direction: column;
            gap: 15px;
            margin-top: 30px;
        }

        .choice-btn {
            padding: 15px 25px;
            background: linear-gradient(135deg, #FFD6E8 0%, #E6D6FF 100%);
            border: 2px solid #C994CC;
            border-radius: 10px;
            font-size: 1.05em;
            color: #333;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: bold;
        }

        .choice-btn:hover {
            background: linear-gradient(135deg, #FFC7E0 0%, #D6C6FF 100%);
            transform: translateX(5px);
            box-shadow: 0 4px 12px rgba(201, 148, 204, 0.4);
        }

        .choice-btn:active {
            transform: translateX(2px);
        }

        .close-btn {
            padding: 10px 20px;
            background: linear-gradient(135deg, #FFB6D9 0%, #FFC7E0 100%);
            border: 2px solid #FF6B9D;
            border-radius: 8px;
            font-size: 1em;
            color: #fff;
            cursor: pointer;
            margin-top: 20px;
            transition: all 0.3s ease;
        }

        .close-btn:hover {
            background: linear-gradient(135deg, #FF9BCF 0%, #FFB6D9 100%);
        }

        .affection-meter {
            margin: 20px 0;
            font-size: 1.1em;
            color: #C994CC;
        }

        .affection-bar {
            width: 100%;
            height: 30px;
            background: #FFE6F0;
            border: 2px solid #FF6B9D;
            border-radius: 15px;
            overflow: hidden;
            margin-top: 10px;
        }

        .affection-fill {
            height: 100%;
            background: linear-gradient(90deg, #FF6B9D 0%, #FFB6D9 100%);
            width: 0%;
            transition: width 0.5s ease;
        }

        .status-text {
            font-size: 1.2em;
            color: #FF6B9D;
            margin-top: 10px;
            font-weight: bold;
        }

        @media (max-width: 600px) {
            .title {
                font-size: 2.5em;
            }

            .modal-content {
                padding: 25px;
            }

            .character-select {
                grid-template-columns: repeat(2, 1fr);
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="title">💝 原神恋爱模拟器 💝</div>
        <div class="subtitle">与您喜爱的男性角色开启浪漫之旅</div>
        
        <div class="character-select">
            <button class="character-btn" onclick="startGame('迪卢克')">
                🔥 迪卢克
            </button>
            <button class="character-btn" onclick="startGame('钟离')">
                🪨 钟离
            </button>
            <button class="character-btn" onclick="startGame('温迪')">
                🌪️ 温迪
            </button>
            <button class="character-btn" onclick="startGame('阿贝多')">
                ✨ 阿贝多
            </button>
            <button class="character-btn" onclick="startGame('夜兰')">
                💜 夜兰
            </button>
            <button class="character-btn" onclick="startGame('凯亚')">
                ❄️ 凯亚
            </button>
            <button class="character-btn" onclick="startGame('托马')">
                🔥 托马
            </button>
            <button class="character-btn" onclick="startGame('五郎')">
                🐺 五郎
            </button>
        </div>
    </div>

    <!-- 弹窗容器 -->
    <div id="dialogModal" class="modal">
        <div class="modal-content">
            <div class="character-image" id="characterEmoji">💝</div>
            <h2 id="characterName">角色名称</h2>
            <p id="dialogText">对话内容</p>
            <div class="affection-meter">
                <div>好感度</div>
                <div class="affection-bar">
                    <div class="affection-fill" id="affectionFill"></div>
                </div>
                <div class="status-text" id="affectionStatus">普通</div>
            </div>
            <div class="choices" id="choicesContainer"></div>
            <button class="close-btn" id="closeBtn" onclick="closeDialog()" style="display:none;">下一步</button>
        </div>
    </div>

    <script>
        // 游戏数据
        const characters = {
            '迪卢克': {
                emoji: '🔥',
                color: '#FFD6A5',
                storyline: [
                    {
                        text: "在晨曦酒馆的角落里，迪卢克抬起头，目光中闪烁着火焰般的热情。",
                        choices: [
                            { text: "坐在他身边聊天", next: 1, affection: 10 },
                            { text: "主动献殷勤", next: 2, affection: 15 }
                        ]
                    },
                    {
                        text: '"今晚月色不错，想出去散散步吗？" 他的声音低沉而富有磁性。',
                        choices: [
                            { text: "欣然同意", next: 3, affection: 20 },
                            { text: "需要考虑一下", next: 4, affection: 5 }
                        ]
                    },
                    {
                        text: '"你的热情打动了我。" 他轻声说道，目光变得柔和。',
                        choices: [
                            { text: "害羞地笑了", next: 3, affection: 25 },
                            { text: "镇定地回应", next: 5, affection: 15 }
                        ]
                    },
                    {
                        text: '"能和你在月下漫步，这是我最大的幸福。" 迪卢克轻轻握住了你的手。',
                        choices: [
                            { text: "贴近他的身体", next: 6, affection: 30 },
                            { text: "温柔地回握", next: 7, affection: 20 }
                        ]
                    },
                    {
                        text: '"也许我们可以更进一步了解彼此。" 他认真地看着你。',
                        choices: [
                            { text: "坦露心声", next: 8, affection: 25 },
                            { text: "先慢慢来", next: 9, affection: 10 }
                        ]
                    },
                    {
                        text: '"与其他任何人相比，你都特别。" 他的嘴角露出难得一见的微笑。',
                        choices: [
                            { text: "主动吻他", next: 10, affection: 40 },
                            { text: "享受这个时刻", next: 11, affection: 25 }
                        ]
                    },
                    {
                        text: '"你的温柔如同月光般温暖我的心。" 迪卢克紧紧拥抱了你。',
                        choices: [
                            { text: "投入拥抱", next: 10, affection: 35 },
                            { text: "享受宁静", next: 12, affection: 20 }
                        ]
                    },
                    {
                        text: '"我想和你一起创造更多回忆。" 他在你耳边轻声说。',
                        choices: [
                            { text: "YES！答应他", next: 13, affection: 50 },
                            { text: "让我们走一步看一步", next: 14, affection: 30 }
                        ]
                    },
                    {
                        text: '"我很感激，但我们有的是时间。" 他的目光温柔如水。',
                        choices: [
                            { text: "深情对视", next: 15, affection: 20 },
                            { text: "话题转向彼此的过去", next: 16, affection: 15 }
                        ]
                    },
                    {
                        text: '"你的热情点燃了我心中的火焰。" 他深情地看着你的眼睛。',
                        choices: [
                            { text: "表达你的感受", next: 13, affection: 40 },
                            { text: "享受当下", next: 12, affection: 25 }
                        ]
                    },
                    {
                        text: '"我们的故事，才刚刚开始。" 迪卢克紧紧握着你的手。✨ 攻略成功！好感度满表！',
                        choices: [
                            { text: "🎉 结束，重新开始", next: 0, affection: 0, isEnding: true },
                            { text: "看看其他男角色", next: -1, affection: 0, isEnding: true }
                        ]
                    },
                    {
                        text: '"这一刻，我只想和你共享。" 月光下，迪卢克的身影显得格外温柔。',
                        choices: [
                            { text: "再看一遍", next: 0, affection: 0, isEnding: true },
                            { text: "选择其他角色", next: -1, affection: 0, isEnding: true }
                        ]
                    },
                    {
                        text: '"从今以后，我就是你的了。" 他紧紧拥抱着你。🌟 完美结局达成！',
                        choices: [
                            { text: "🎊 重新开始", next: 0, affection: 0, isEnding: true },
                            { text: "返回角色选择", next: -1, affection: 0, isEnding: true }
                        ]
                    },
                    {
                        text: '"我会等你，只要你需要。" 迪卢克耐心地看着你。',
                        choices: [
                            { text: "下一场景", next: 17, affection: 15 },
                            { text: "返回开始", next: 0, affection: 0 }
                        ]
                    }
                ]
            },
            '钟离': {
                emoji: '🪨',
                color: '#D4A574',
                storyline: [
                    {
                        text: "在绝云间，钟离那深邃的眼眸望向远方。他转身，注意到了你。",
                        choices: [
                            { text: "礼貌地问候", next: 1, affection: 10 },
                            { text: "直接靠近他", next: 2, affection: 12 }
                        ]
                    },
                    {
                        text: '"岁月流逝，但遇见你是最好的意外。" 钟离用那低沉的嗓音说道。',
                        choices: [
                            { text: "聆听他的故事", next: 3, affection: 15 },
                            { text: "表达你的感受", next: 4, affection: 18 }
                        ]
                    },
                    {
                        text: '"你散发出的光芒，让我想起了过去的美好。" 他向你靠近。',
                        choices: [
                            { text: "害羞地低头", next: 5, affection: 12 },
                            { text: "直视他的眼睛", next: 6, affection: 20 }
                        ]
                    },
                    {
                        text: '"千百年来，我从未想过会有人让我如此在意。" 钟离的语气中带有柔情。',
                        choices: [
                            { text: "主动握他的手", next: 7, affection: 22 },
                            { text: "温柔地靠在他身上", next: 8, affection: 25 }
                        ]
                    },
                    {
                        text: '"你是我在这个世界上最珍贵的事物。"',
                        choices: [
                            { text: "深情表白", next: 9, affection: 28 },
                            { text: "享受宁静", next: 10, affection: 18 }
                        ]
                    },
                    {
                        text: '"别担心，与你在一起，我已经找到了永恒的意义。"',
                        choices: [
                            { text: "靠在他怀里", next: 11, affection: 30 },
                            { text: "紧紧拥抱他", next: 12, affection: 32 }
                        ]
                    },
                    {
                        text: '"我想与你携手，度过更多的岁月。" 他轻轻抚摸你的脸颊。',
                        choices: [
                            { text: "主动亲吻他", next: 13, affection: 40 },
                            { text: "缓缓靠近他", next: 14, affection: 35 }
                        ]
                    },
                    {
                        text: '"你温暖的存在，融化了我千年的冰冷。" 钟离紧抱着你。',
                        choices: [
                            { text: "表达永恒的承诺", next: 15, affection: 45 },
                            { text: "沉浸在这个时刻", next: 16, affection: 35 }
                        ]
                    },
                    {
                        text: '"我要告诉你——你对我来说意味着一切。" 他的目光无比深情。',
                        choices: [
                            { text: "YES！永远和他在一起", next: 17, affection: 50 },
                            { text: "继续听他诉说", next: 18, affection: 30 }
                        ]
                    },
                    {
                        text: '"时间会改变很多，但改变不了我对你的感情。" 他吻了你的额头。',
                        choices: [
                            { text: "主动拥抱", next: 17, affection: 42 },
                            { text: "相拥而眠", next: 16, affection: 32 }
                        ]
                    },
                    {
                        text: '"从此，我的故事里，只有你。" 钟离深情地看着你。✨ 完美结局！',
                        choices: [
                            { text: "🎉 再看一遍", next: 0, affection: 0, isEnding: true },
                            { text: "选择其他角色", next: -1, affection: 0, isEnding: true }
                        ]
                    },
                    {
                        text: '"无论多少岁月流逝，你都是我的唯一。"💫 钟离说出了永恒的誓言！',
                        choices: [
                            { text: "🌟 开始新的故事", next: 0, affection: 0, isEnding: true },
                            { text: "返回角色选择", next: -1, affection: 0, isEnding: true }
                        ]
                    },
                    {
                        text: '"在我亿年的生命中，没有任何时刻比现在更珍贵。"',
                        choices: [
                            { text: "下一场景", next: 19, affection: 20 },
                            { text: "返回开始", next: 0, affection: 0 }
                        ]
                    }
                ]
            },
            '温迪': {
                emoji: '🌪️',
                color: '#B3E5FC',
                storyline: [
                    {
                        text: "温迪坐在风之城的高塔上，吹奏着悠扬的竖琴。突然，他注意到了你。",
                        choices: [
                            { text: "赞美他的音乐", next: 1, affection: 12 },
                            { text: "坐在他身边", next: 2, affection: 14 }
                        ]
                    },
                    {
                        text: '"啊，又有一个欣赏我音乐的人来了！" 温迪调皮地眨眼。',
                        choices: [
                            { text: "跟他开玩笑", next: 3, affection: 13 },
                            { text: "认真地表达欣赏", next: 4, affection: 16 }
                        ]
                    },
                    {
                        text: '"你的笑容像春风一样温暖。" 温迪的表情突然变得温柔。',
                        choices: [
                            { text: "脸红害羞", next: 5, affection: 15 },
                            { text: "主动靠近", next: 6, affection: 18 }
                        ]
                    },
                    {
                        text: '"其实，我想为你谱写一首独特的曲子。" 他开始弹奏起来。',
                        choices: [
                            { text: "陶醉于音乐中", next: 7, affection: 17 },
                            { text: "握住他的手", next: 8, affection: 20 }
                        ]
                    },
                    {
                        text: '"这首曲子名叫——你的名字。" 温迪温柔地看着你。',
                        choices: [
                            { text: "感动地哭了", next: 9, affection: 22 },
                            { text: "轻声说出爱意", next: 10, affection: 25 }
                        ]
                    },
                    {
                        text: '"我想用一生的风，吹干你眼角的泪水。" 他擦去你的泪水。',
                        choices: [
                            { text: "靠在他肩上", next: 11, affection: 24 },
                            { text: "拥抱他", next: 12, affection: 28 }
                        ]
                    },
                    {
                        text: '"我们的故事，就像风一样自由而美好。" 温迪轻声说。',
                        choices: [
                            { text: "紧紧牵住他的手", next: 13, affection: 26 },
                            { text: "跟他在风中舞蹈", next: 14, affection: 30 }
                        ]
                    },
                    {
                        text: '"跟我一起飞翔吧，去看更广阔的世界。" 他邀请你。',
                        choices: [
                            { text: "答应他的邀请", next: 15, affection: 32 },
                            { text: "主动亲吻他", next: 16, affection: 38 }
                        ]
                    },
                    {
                        text: '"在所有的自由中，我最珍视与你在一起的时光。"',
                        choices: [
                            { text: "承诺永远追随", next: 17, affection: 40 },
                            { text: "享受自由的爱", next: 18, affection: 35 }
                        ]
                    },
                    {
                        text: '"让我用音乐诉说永恒的承诺。" 温迪再次为你弹奏。',
                        choices: [
                            { text: "与他一起歌唱", next: 17, affection: 42 },
                            { text: "沉醉于他的音乐", next: 16, affection: 38 }
                        ]
                    },
                    {
                        text: '"你就是我歌中最美的旋律。" 温迪深情地吻了你。✨ 大成功！',
                        choices: [
                            { text: "🎉 再来一遍", next: 0, affection: 0, isEnding: true },
                            { text: "选择其他角色", next: -1, affection: 0, isEnding: true }
                        ]
                    },
                    {
                        text: '"让我们一起创造属于我们的风之歌。"💫 完美结局！',
                        choices: [
                            { text: "🌟 新的开始", next: 0, affection: 0, isEnding: true },
                            { text: "返回角色选择", next: -1, affection: 0, isEnding: true }
                        ]
                    }
                ]
            },
            '阿贝多': {
                emoji: '✨',
                color: '#F0F4C3',
                storyline: [
                    {
                        text: "在雪山顶端，阿贝多专注地进行着他的实验。你的到来打破了寂静。",
                        choices: [
                            { text: "询问他的研究", next: 1, affection: 13 },
                            { text: "静静地站在一旁", next: 2, affection: 11 }
                        ]
                    },
                    {
                        text: '"哦，是你来了。" 他抬起头，眼中闪烁着光芒。"你对创造感兴趣吗？"',
                        choices: [
                            { text: '"非常感兴趣。"', next: 3, affection: 14 },
                            { text: '"更对你感兴趣。"', next: 4, affection: 18 }
                        ]
                    },
                    {
                        text: '"你的存在本身就像一个奇迹。" 他放下实验器材。',
                        choices: [
                            { text: "被他的话打动", next: 5, affection: 16 },
                            { text: "主动靠近他", next: 6, affection: 19 }
                        ]
                    },
                    {
                        text: '"在所有的生命中，能遇见你是最完美的设计。" 他接近你。',
                        choices: [
                            { text: "紧张地后退", next: 7, affection: 12 },
                            { text: "勇敢地对视", next: 8, affection: 22 }
                        ]
                    },
                    {
                        text: '"我想，我理解了真实之剑的真谛。你就是答案。" 他的声音温柔而坚定。',
                        choices: [
                            { text: "热泪盈眶", next: 9, affection: 20 },
                            { text: "用行动回应他", next: 10, affection: 25 }
                        ]
                    },
                    {
                        text: '"让我为你创造一个属于我们的世界。" 他轻轻握住你的手。',
                        choices: [
                            { text: "害羞地握回", next: 11, affection: 21 },
                            { text: "紧紧拥抱他", next: 12, affection: 28 }
                        ]
                    },
                    {
                        text: '"你让我的研究有了新的意义——爱。" 阿贝多深情地看着你。',
                        choices: [
                            { text: "亲吻他", next: 13, affection: 35 },
                            { text: "靠在他怀里", next: 14, affection: 26 }
                        ]
                    },
                    {
                        text: '"也许，永恒之花就是为了见证我们的爱情。"',
                        choices: [
                            { text: "承诺永远爱他", next: 15, affection: 40 },
                            { text: "享受这个时刻", next: 16, affection: 30 }
                        ]
                    },
                    {
                        text: '"在无限的可能性中，我只选择与你同行。" 他吻了你的额头。',
                        choices: [
                            { text: "主动加深吻", next: 17, affection: 45 },
                            { text: "温柔地相拥", next: 18, affection: 35 }
                        ]
                    },
                    {
                        text: '"你完成了我。" 阿贝多拥抱了你。',
                        choices: [
                            { text: "说出永恒的承诺", next: 17, affection: 48 },
                            { text: "享受拥抱", next: 16, affection: 32 }
                        ]
                    },
                    {
                        text: '"从此，我的世界里只有你的光芒。"✨ 完美攻略！',
                        choices: [
                            { text: "🎉 再来一次", next: 0, affection: 0, isEnding: true },
                            { text: "选择其他角色", next: -1, affection: 0, isEnding: true }
                        ]
                    },
                    {
                        text: '"爱你，就是我最伟大的创造。"💫 终极结局！',
                        choices: [
                            { text: "🌟 新开始", next: 0, affection: 0, isEnding: true },
                            { text: "返回角色选择", next: -1, affection: 0, isEnding: true }
                        ]
                    }
                ]
            },
            '夜兰': {
                emoji: '💜',
                color: '#E1BEE7',
                storyline: [
                    {
                        text: "在烟火气中，神秘的夜兰转身，那紫色的眼眸注视着你。",
                        choices: [
                            { text: "勇敢地靠近", next: 1, affection: 14 },
                            { text: "礼貌地打招呼", next: 2, affection: 10 }
                        ]
                    },
                    {
                        text: '"你敢接近我？我很欣赏你的胆量。" 夜兰嘴角泛起神秘的笑。',
                        choices: [
                            { text: "我喜欢你的神秘", next: 3, affection: 16 },
                            { text: "请教我你的秘密", next: 4, affection: 12 }
                        ]
                    },
                    {
                        text: '"其实...我在等你。" 她的表情变得温柔。',
                        choices: [
                            { text: "握住她的手", next: 5, affection: 18 },
                            { text: "靠近她", next: 6, affection: 20 }
                        ]
                    },
                    {
                        text: '"在无数的命运中，我选择与你同行。" 夜兰轻声说。',
                        choices: [
                            { text: "深情对视", next: 7, affection: 19 },
                            { text: "主动拥抱", next: 8, affection: 22 }
                        ]
                    },
                    {
                        text: '"我要告诉你——你改变了一切。" 她紧紧拥抱你。',
                        choices: [
                            { text: "轻声说爱你", next: 9, affection: 25 },
                            { text: "回抱她", next: 10, affection: 23 }
                        ]
                    },
                    {
                        text: '"与你在一起，我不再需要隐瞒。" 夜兰抚摸你的脸颊。',
                        choices: [
                            { text: "亲吻她", next: 11, affection: 32 },
                            { text: "温柔地靠在她身上", next: 12, affection: 26 }
                        ]
                    },
                    {
                        text: '"你就是我命运的答案。"',
                        choices: [
                            { text: "永远爱她", next: 13, affection: 35 },
                            { text: "享受此刻", next: 14, affection: 28 }
                        ]
                    },
                    {
                        text: '"让我们一起创造新的命运之线。" 她拉着你的手。',
                        choices: [
                            { text: "紧紧牵手跑向远方", next: 15, affection: 40 },
                            { text: "深吻她", next: 16, affection: 42 }
                        ]
                    },
                    {
                        text: '"从今以后，我只为你而活。" 夜兰的眼中只有你。',
                        choices: [
                            { text: "承诺相守一生", next: 17, affection: 45 },
                            { text: "相拥在夜色中", next: 18, affection: 38 }
                        ]
                    },
                    {
                        text: '"不管多少个平行线，我都会找到你。"',
                        choices: [
                            { text: "一起面对未来", next: 17, affection: 48 },
                            { text: "沉浸在他的怀抱", next: 16, affection: 40 }
                        ]
                    },
                    {
                        text: '"你就是我最大的秘密，也是我最想分享的一切。"✨ 完美结局！',
                        choices: [
                            { text: "🎉 再看", next: 0, affection: 0, isEnding: true },
                            { text: "选择其他角色", next: -1, affection: 0, isEnding: true }
                        ]
                    },
                    {
                        text: '"你改写了我的所有命运。"💫 永恒结局！',
                        choices: [
                            { text: "🌟 新的故事", next: 0, affection: 0, isEnding: true },
                            { text: "返回选择", next: -1, affection: 0, isEnding: true }
                        ]
                    }
                ]
            },
            '凯亚': {
                emoji: '❄️',
                color: '#B3E5FC',
                storyline: [
                    {
                        text: "在蒙德城的酒馆里，凯亚那充满魅力的笑容对着你。",
                        choices: [
                            { text: "被他的魅力吸引", next: 1, affection: 15 },
                            { text: "保持矜持", next: 2, affection: 10 }
                        ]
                    },
                    {
                        text: '"嘿，你也被我迷住了吗？" 凯亚调皮地眨了一只眼。',
                        choices: [
                            { text: "直率地承认", next: 3, affection: 18 },
                            { text: "用玩笑回应", next: 4, affection: 14 }
                        ]
                    },
                    {
                        text: '"其实我在开玩笑。你的真实让我看到了不同的东西。" 他的表情变得认真。',
                        choices: [
                            { text: "靠近他", next: 5, affection: 19 },
                            { text: "询问他的真实想法", next: 6, affection: 16 }
                        ]
                    },
                    {
                        text: '"我很少在意什么，但你不同。" 凯亚认真地看着你。',
                        choices: [
                            { text: "握住他的手", next: 7, affection: 21 },
                            { text: "靠在他身上", next: 8, affection: 20 }
                        ]
                    },
                    {
                        text: '"你让我重新相信爱情。" 他柔和地说。',
                        choices: [
                            { text: "热泪盈眶", next: 9, affection: 23 },
                            { text: "主动拥抱", next: 10, affection: 26 }
                        ]
                    },
                    {
                        text: '"在我冰冷的世界里，你是唯一的温暖。" 凯亚拉近距离。',
                        choices: [
                            { text: "害羞地脸红", next: 11, affection: 22 },
                            { text: "深情对视", next: 12, affection: 28 }
                        ]
                    },
                    {
                        text: '"我想，是时候让你知道真实的我了。" 他在你耳边轻声说。',
                        choices: [
                            { text: "主动亲吻", next: 13, affection: 35 },
                            { text: "温柔地靠近", next: 14, affection: 30 }
                        ]
                    },
                    {
                        text: '"你愿意融化我的冰冷吗？" 凯亚问。',
                        choices: [
                            { text: "YES，永远", next: 15, affection: 38 },
                            { text: "用拥抱回答", next: 16, affection: 33 }
                        ]
                    },
                    {
                        text: '"我要告诉全世界，你是我最珍贵的。"',
                        choices: [
                            { text: "一起面向世界", next: 17, affection: 42 },
                            { text: "沉浸在私密时刻", next: 18, affection: 35 }
                        ]
                    },
                    {
                        text: '"从此，我为你融化一切冰冷。" 凯亚深情地吻了你。',
                        choices: [
                            { text: "热烈回应", next: 17, affection: 48 },
                            { text: "享受此刻", next: 16, affection: 38 }
                        ]
                    },
                    {
                        text: '"你就是我生命中最温暖的光。"✨ 完美攻略达成！',
                        choices: [
                            { text: "🎉 重新来过", next: 0, affection: 0, isEnding: true },
                            { text: "选择其他角色", next: -1, affection: 0, isEnding: true }
                        ]
                    },
                    {
                        text: '"我爱你，远超我对任何东西的理解。"💫 终极幸福结局！',
                        choices: [
                            { text: "🌟 新的故事", next: 0, affection: 0, isEnding: true },
                            { text: "返回选择", next: -1, affection: 0, isEnding: true }
                        ]
                    }
                ]
            },
            '托马': {
                emoji: '🔥',
                color: '#FFCCBC',
                storyline: [
                    {
                        text: "在稻妻的街道上，热心的托马正在帮助他人。他转身看到了你。",
                        choices: [
                            { text: "靠近他，帮忙", next: 1, affection: 14 },
                            { text: "安静地观察他", next: 2, affection: 11 }
                        ]
                    },
                    {
                        text: '"啊，有人来帮我了！" 托马热情地笑了。"你很特别。"',
                        choices: [
                            { text: "询问他的故事", next: 3, affection: 13 },
                            { text: "直言对他有好感", next: 4, affection: 17 }
                        ]
                    },
                    {
                        text: '"我喜欢帮助别人，但最想帮助的就是你。" 他的眼神温暖。',
                        choices: [
                            { text: "被他感动", next: 5, affection: 16 },
                            { text: "主动靠近", next: 6, affection: 19 }
                        ]
                    },
                    {
                        text: '"或许命运让我们相遇，是为了这一刻。" 托马温柔地看着你。',
                        choices: [
                            { text: "紧张地笑了", next: 7, affection: 15 },
                            { text: "主动握他的手", next: 8, affection: 21 }
                        ]
                    },
                    {
                        text: '"我想为你做任何事。" 他的声音里充满真挚。',
                        choices: [
                            { text: "热泪盈眶", next: 9, affection: 19 },
                            { text: "拥抱他", next: 10, affection: 24 }
                        ]
                    },
                    {
                        text: '"你就是我心中最温暖的存在。" 托马轻轻抚摸你的脸。',
                        choices: [
                            { text: "闭上眼享受", next: 11, affection: 22 },
                            { text: "主动亲吻", next: 12, affection: 30 }
                        ]
                    },
                    {
                        text: '"我想保护你，直到永远。"',
                        choices: [
                            { text: "承诺相信他", next: 13, affection: 27 },
                            { text: "靠在他怀里", next: 14, affection: 25 }
                        ]
                    },
                    {
                        text: '"让我们一起面对所有的困难。" 他紧紧拉着你的手。',
                        choices: [
                            { text: "紧紧拥抱", next: 15, affection: 35 },
                            { text: "深情对视并点头", next: 16, affection: 32 }
                        ]
                    },
                    {
                        text: '"你改变了我的人生意义。" 托马的眼中闪烁着泪光。',
                        choices: [
                            { text: "擦去他的泪水", next: 17, affection: 38 },
                            { text: "亲吻他的泪水", next: 18, affection: 42 }
                        ]
                    },
                    {
                        text: '"从此，我生命的每一分每一秒都是为了你。"',
                        choices: [
                            { text: "永远爱他", next: 17, affection: 45 },
                            { text: "享受这份爱", next: 16, affection: 38 }
                        ]
                    },
                    {
                        text: '"你是我生命中最有意义的冒险。"✨ 幸福结局！',
                        choices: [
                            { text: "🎉 再来一遍", next: 0, affection: 0, isEnding: true },
                            { text: "选择其他角色", next: -1, affection: 0, isEnding: true }
                        ]
                    },
                    {
                        text: '"我爱你，无条件，永远。"💫 真实结局！',
                        choices: [
                            { text: "🌟 新的冒险", next: 0, affection: 0, isEnding: true },
                            { text: "返回选择", next: -1, affection: 0, isEnding: true }
                        ]
                    }
                ]
            },
            '五郎': {
                emoji: '🐺',
                color: '#C8E6C9',
                storyline: [
                    {
                        text: "在稻妻的山林间，忠诚的五郎正在守卫领地。他察觉到了你的靠近。",
                        choices: [
                            { text: "温柔地靠近", next: 1, affection: 13 },
                            { text: "恭敬地站着", next: 2, affection: 10 }
                        ]
                    },
                    {
                        text: '"是你...我很高兴。" 五郎的尾巴开始摇晃。',
                        choices: [
                            { text: "摸摸他的头", next: 3, affection: 16 },
                            { text: "询问他的故事", next: 4, affection: 12 }
                        ]
                    },
                    {
                        text: '"你对我来说很特别。" 他的眼神温暖而深情。',
                        choices: [
                            { text: "靠在他身上", next: 5, affection: 17 },
                            { text: "主动拥抱", next: 6, affection: 20 }
                        ]
                    },
                    {
                        text: '"我想永远保护你。" 五郎坚定地说。',
                        choices: [
                            { text: "感到被保护", next: 7, affection: 15 },
                            { text: "亲吻他的额头", next: 8, affection: 21 }
                        ]
                    },
                    {
                        text: '"你是我生命中最重要的人。" 他温柔地抚摸你的脸。',
                        choices: [
                            { text: "闭上眼享受", next: 9, affection: 19 },
                            { text: "主动亲吻", next: 10, affection: 27 }
                        ]
                    },
                    {
                        text: '"与你同行，是我最大的幸福。"',
                        choices: [
                            { text: "紧紧拥抱", next: 11, affection: 23 },
                            { text: "承诺永远陪伴", next: 12, affection: 26 }
                        ]
                    },
                    {
                        text: '"我会为你赴汤蹈火。" 五郎的眼中闪烁着决心。',
                        choices: [
                            { text: "拉近距离", next: 13, affection: 30 },
                            { text: "深情对视", next: 14, affection: 28 }
                        ]
                    },
                    {
                        text: '"让我们一起面对所有。" 他紧紧握住你的手。',
                        choices: [
                            { text: "一起向前奔跑", next: 15, affection: 36 },
                            { text: "享受这个时刻", next: 16, affection: 32 }
                        ]
                    },
                    {
                        text: '"你完成了我的生命。" 五郎的声音充满爱意。',
                        choices: [
                            { text: "热烈回应", next: 17, affection: 42 },
                            { text: "温柔相拥", next: 18, affection: 38 }
                        ]
                    },
                    {
                        text: '"无论多少时光，我都只属于你。"',
                        choices: [
                            { text: "承诺相守一生", next: 17, affection: 48 },
                            { text: "享受永恒时刻", next: 16, affection: 40 }
                        ]
                    },
                    {
                        text: '"你就是我生命中的光。"✨ 完美结局！',
                        choices: [
                            { text: "🎉 再看一遍", next: 0, affection: 0, isEnding: true },
                            { text: "选择其他角色", next: -1, affection: 0, isEnding: true }
                        ]
                    },
                    {
                        text: '"我永远爱你。"💫 永恒的爱！',
                        choices: [
                            { text: "🌟 新的故事", next: 0, affection: 0, isEnding: true },
                            { text: "返回选择", next: -1, affection: 0, isEnding: true }
                        ]
                    }
                ]
            }
        };

        let currentCharacter = null;
        let currentStoryIndex = 0;
        let totalAffection = 0;

        function startGame(characterName) {
            currentCharacter = characterName;
            currentStoryIndex = 0;
            totalAffection = 0;
            showDialog();
        }

        function showDialog() {
            if (!currentCharacter || !characters[currentCharacter]) return;

            const character = characters[currentCharacter];
            const dialog = character.storyline[currentStoryIndex];

            if (!dialog) {
                alert("故事结束！");
                location.reload();
                return;
            }

            document.getElementById('characterEmoji').textContent = character.emoji;
            document.getElementById('characterName').textContent = currentCharacter;
            document.getElementById('dialogText').textContent = dialog.text;

            updateAffection();
            renderChoices(dialog.choices);

            const modal = document.getElementById('dialogModal');
            modal.style.display = 'block';
        }

        function renderChoices(choices) {
            const container = document.getElementById('choicesContainer');
            container.innerHTML = '';

            choices.forEach((choice, index) => {
                const btn = document.createElement('button');
                btn.className = 'choice-btn';
                btn.textContent = choice.text;
                btn.onclick = () => {
                    totalAffection += choice.affection;
                    currentStoryIndex = choice.next;

                    if (choice.isEnding) {
                        setTimeout(() => {
                            closeDialog();
                            startGame('迪卢克');
                        }, 500);
                    } else if (choice.next === -1) {
                        closeDialog();
                        location.reload();
                    } else {
                        showDialog();
                    }
                };
                container.appendChild(btn);
            });
        }

        function updateAffection() {
            const maxAffection = 100;
            const percentage = Math.min(totalAffection, maxAffection);
            document.getElementById('affectionFill').style.width = percentage + '%';

            let status = '';
            if (percentage < 20) status = '陌生人 😐';
            else if (percentage < 40) status = '朋友 😊';
            else if (percentage < 60) status = '亲密 😍';
            else if (percentage < 80) status = '深爱 😘';
            else status = '永恒的爱 💕';

            document.getElementById('affectionStatus').textContent = status;
        }

        function closeDialog() {
            const modal = document.getElementById('dialogModal');
            modal.style.display = 'none';
        }

        // 点击弹窗外面关闭
        window.onclick = function(event) {
            const modal = document.getElementById('dialogModal');
            if (event.target === modal) {
                modal.style.display = 'none';
            }
        };
    </script>
</body>
</html>
