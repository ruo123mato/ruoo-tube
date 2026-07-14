# ruoo-tube
ユーチューブ風サイト
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>検索機能付き YouTubeプレイヤー</title>
    <style>
        body {
            font-family: 'Helvetica Neue', Arial, sans-serif;
            background-color: #f4f4f7;
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        .container {
            max-width: 900px;
            width: 100%;
        }
        h1 {
            text-align: center;
            color: #333;
        }
        .api-box, .search-box {
            background: white;
            padding: 15px;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
            margin-bottom: 15px;
            display: flex;
            gap: 10px;
        }
        input[type="text"] {
            flex: 1;
            padding: 12px;
            font-size: 15px;
            border: 1px solid #ddd;
            border-radius: 6px;
        }
        button {
            padding: 12px 24px;
            font-size: 15px;
            background-color: #ff0000;
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-weight: bold;
        }
        button:hover {
            background-color: #cc0000;
        }
        .main-layout {
            display: grid;
            grid-template-columns: 1.8fr 1.2fr;
            gap: 20px;
            margin-top: 20px;
        }
        @media (max-width: 768px) {
            .main-layout { grid-template-columns: 1fr; }
        }
        .video-container {
            position: relative;
            padding-bottom: 56.25%;
            height: 0;
            overflow: hidden;
            background: #000;
            border-radius: 8px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }
        .video-container iframe {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%; border: 0;
        }
        .search-results {
            background: white;
            border-radius: 8px;
            padding: 15px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
            max-height: 450px;
            overflow-y: auto;
        }
        .search-results h3 { margin-top: 0; color: #555; }
        .video-item {
            display: flex;
            gap: 10px;
            margin-bottom: 12px;
            cursor: pointer;
            padding: 8px;
            border-radius: 6px;
            transition: background 0.2s;
        }
        .video-item:hover { background-color: #f0f0f0; }
        .video-item img {
            width: 120px;
            height: 68px;
            object-fit: cover;
            border-radius: 4px;
        }
        .video-info {
            display: flex;
            flex-direction: column;
            justify-content: flex-start;
        }
        .video-title {
            font-size: 13px;
            font-weight: bold;
            color: #222;
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }
        .channel-title { font-size: 11px; color: #666; margin-top: 4px; }
    </style>
</head>
<body>

<div class="container">
    <h1>検索機能付きプレイヤー</h1>
    
    <!-- APIキー入力欄（GitHubにキーを直接書き込んで公開しないための安全策） -->
    <div class="api-box">
        <input type="text" id="apiKey" placeholder="YouTube Data API キーを入力してください">
    </div>

    <!-- 検索・URL入力欄 -->
    <div class="search-box">
        <input type="text" id="queryInput" placeholder="キーワードを入力して検索、または動画URLを貼り付け">
        <button onclick="handleSearchOrLoad()">実行</button>
    </div>

    <!-- メインレイアウト -->
    <div class="main-layout">
        <!-- 左側：プレイヤー -->
        <div>
            <div class="video-container">
                <iframe id="player" src="https://youtube.com" allowfullscreen></iframe>
            </div>
        </div>

        <!-- 右側：検索結果リスト -->
        <div class="search-results">
            <h3>検索結果</h3>
            <div id="resultsList">キーワードを入力して「実行」を押してください。</div>
        </div>
    </div>
</div>

<script>
    // URLから動画IDを抜く関数
    function extractVideoId(url) {
        const regExp = /^.*(youtu.be\/|v\/|u\/\w\/|embed\/|watch\?v=|\&v=)([^#\&\?]*).*/;
        const match = url.match(regExp);
        return (match && match[2].length === 11) ? match[2] : (url.trim().length === 11 ? url.trim() : null);
    }

    // プレイヤーに動画をセットする関数
    function playVideo(videoId) {
        document.getElementById('player').src = "https://youtube.com" + videoId;
    }

    // 実行ボタンが押されたときの処理
    function handleSearchOrLoad() {
        const input = document.getElementById('queryInput').value.trim();
        if (!input) return;

        const videoId = extractVideoId(input);

        // 入力がURL（またはID単体）ならそのまま再生
        if (videoId) {
            playVideo(videoId);
        } else {
            // URLでなければキーワード検索を実行
            searchYoutube(input);
        }
    }

    // YouTube APIを使って検索する関数
    async function searchYoutube(query) {
        const apiKey = document.getElementById('apiKey').value.trim();
        const resultsList = document.getElementById('resultsList');

        if (!apiKey) {
            alert('検索機能を使うには、YouTube Data API キーが必要です。上の入力欄に入れてください。');
            return;
        }

        resultsList.innerHTML = "検索中...";

        const url = `https://googleapis.com{encodeURIComponent(query)}&type=video&key=${apiKey}`;

        try {
            const response = await fetch(url);
            const data = await response.json();

            if (data.error) {
                resultsList.innerHTML = `<span style="color:red;">エラー: ${data.error.message}</span>`;
                return;
            }

            if (!data.items || data.items.length === 0) {
                resultsList.innerHTML = "動画が見つかりませんでした。";
                return;
            }

            // 結果リストの描画
            resultsList.innerHTML = "";
            data.items.forEach(item => {
                const videoId = item.id.videoId;
                const title = item.snippet.title;
                const thumbnail = item.snippet.thumbnails.medium.url;
                const channel = item.snippet.channelTitle;

                const itemEl = document.createElement('div');
                itemEl.className = 'video-item';
                itemEl.onclick = () => playVideo(videoId);
                itemEl.innerHTML = `
                    <img src="${thumbnail}" alt="thumbnail">
                    <div class="video-info">
                        <div class="video-title">${title}</div>
                        <div class="channel-title">${channel}</div>
                    </div>
                `;
                resultsList.appendChild(itemEl);
            });

        } catch (error) {
            resultsList.innerHTML = "通信エラーが発生しました。";
            console.error(error);
        }
    }
</script>

</body>
</html>
