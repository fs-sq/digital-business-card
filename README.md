<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>デジタル名刺 | 栄本 真一朗</title>
    <!-- Tailwind CSS CDNを読み込み -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        // Tailwindの設定：日本語フォントとカスタムカラーを設定
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'Noto Sans JP', 'sans-serif'],
                    },
                    colors: {
                        'primary-blue': '#007bff', // メインカラー (信頼感のあるブルー)
                        'text-dark': '#333333',
                        'bg-light': '#f4f7f9',
                        'line-green': '#00C300', // LINE Worksのアイコンカラー用
                        'tiktok-black': '#000000', // TikTokのアイコンカラー用
                    }
                }
            }
        }
    </script>
    <style>
        /* スクロール時の動きをスムーズにする */
        html {
            scroll-behavior: smooth;
        }
        /* アイコンの視認性を上げるためのカスタムCSS */
        .icon-link {
            transition: transform 0.2s, box-shadow 0.2s;
        }
        .icon-link:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 15px rgba(0, 0, 0, 0.1);
        }
    </style>
</head>
<body class="bg-bg-light min-h-screen flex items-center justify-center p-4 font-sans">

    <!-- メインのデジタル名刺カード -->
    <div class="w-full max-w-lg bg-white rounded-xl shadow-2xl overflow-hidden p-8 md:p-10 transform hover:scale-[1.01] transition duration-300">
        
        <!-- 1. ヘッダー/メイン情報 -->
        <header class="text-center pb-6 border-b border-gray-100">
            <!-- ロゴ画像を配置 (w-20 h-20にサイズダウン) -->
            <!-- ユーザーのローカル絶対パス: "C:\Users\栄本 真一朗\Desktop\logo.png" -->
            <!-- Web環境ではHTMLファイルと同じフォルダにある相対パス 'logo.png' を使用します。 -->
            <img src="logo.png" 
                 alt="ロゴ" 
                 class="w-20 h-20 rounded-full mx-auto mb-4 border-2 border-gray-100 shadow object-cover"
                 onerror="this.onerror=null; this.src='https://placehold.co/80x80/cccccc/000000?text=LOGO';" />
            
            <h1 class="text-3xl font-bold text-text-dark mb-0">栄本　真一朗</h1>
            <p class="text-sm text-gray-500 mb-4">SHINICHIROU　EIMOTO</p>
            
            <!-- 役職を2列で表示 -->
            <div class="text-xl font-medium text-primary-blue leading-tight space-y-1">
                <p>移動体事業部</p>
                <p>営業戦略部 兼 法人営業部　部長</p>
            </div>
            
        </header>

        <!-- 2. 詳細情報とアクションボタン -->
        <main class="py-6 space-y-6">
            
            <!-- お問い合わせ情報ブロック -->
            <div class="space-y-3">
                <h2 class="text-lg font-bold text-text-dark border-l-4 border-primary-blue pl-3 mb-4">CONTACT & LINK</h2>
                
                <!-- Eメール (1番目) -->
                <a href="mailto:eimoto@fsquare.co.jp" class="flex items-center p-3 bg-bg-light rounded-lg hover:bg-gray-200 transition">
                    <span class="text-primary-blue mr-3 text-xl">📧</span>
                    <span class="text-text-dark font-medium">メールアドレス:</span>
                    <span class="ml-auto text-gray-600 truncate">eimoto@fsquare.co.jp</span>
                </a>

                <!-- 住所 (追加) -->
                <div class="flex items-start p-3 bg-bg-light rounded-lg">
                    <span class="text-primary-blue mr-3 text-xl flex-shrink-0 mt-0.5">📍</span>
                    <div class="flex-grow">
                        <span class="text-text-dark font-medium block">住所:</span>
                        <span class="text-gray-600">〒541-0054　大阪市中央区南本町3-1-12カネセ中央ビル5階</span>
                    </div>
                </div>

                <!-- 会社電話番号 (追加) -->
                <a href="tel:0662431155" class="flex items-center p-3 bg-bg-light rounded-lg hover:bg-gray-200 transition">
                    <span class="text-primary-blue mr-3 text-xl">☎️</span>
                    <span class="text-text-dark font-medium">会社電話番号:</span>
                    <span class="ml-auto text-gray-600">06-6243-1155</span>
                </a>

                <!-- 携帯番号 (携帯番号のみを残す) -->
                <a href="tel:09066664555" class="flex items-center p-3 bg-bg-light rounded-lg hover:bg-gray-200 transition">
                    <span class="text-primary-blue mr-3 text-xl">📱</span>
                    <span class="text-text-dark font-medium">携帯電話番号:</span>
                    <span class="ml-auto text-gray-600">090-6666-4555</span>
                </a>

                <!-- LINE Works招待リンク (2番目) -->
                <a href="https://works.do/R/ti/p/eimoto@firstsquare" target="_blank" class="flex items-center p-3 bg-bg-light rounded-lg hover:bg-gray-200 transition">
                    <span class="mr-3 text-xl text-line-green">🗨️</span> <!-- LINE Worksアイコンの代替 -->
                    <span class="text-text-dark font-medium">LINE Works:</span>
                    <span class="ml-auto text-primary-blue hover:underline truncate">招待リンク</span>
                </a>
                
                <!-- 会社HP (3番目) -->
                <a href="https://www.f-square.co.jp/" target="_blank" class="flex items-center p-3 bg-bg-light rounded-lg hover:bg-gray-200 transition">
                    <span class="text-primary-blue mr-3 text-xl">🏢</span>
                    <span class="text-text-dark font-medium">会社HP:</span>
                    <span class="ml-auto text-primary-blue hover:underline truncate">f-square.co.jp</span>
                </a>

                <!-- 会社TikTok (4番目, 会社HP形式で表示) -->
                <a href="https://www.tiktok.com/@fssns6?is_from_webapp=1&sender_device=pc" target="_blank" class="flex items-center p-3 bg-bg-light rounded-lg hover:bg-gray-200 transition">
                    <span class="mr-3 text-xl text-tiktok-black">🎵</span>
                    <span class="text-text-dark font-medium">会社TikTok:</span>
                    <span class="ml-auto text-primary-blue hover:underline truncate">@fssns6</span>
                </a>
            </div>

            <!-- ソーシャルメディアアイコン (単独のTikTokアイコンは削除) -->
            <div class="flex justify-center space-x-6 pt-4 border-t border-gray-100">
                <!-- アイコンはリストに追加したため、ここでは削除 -->
            </div>

            <!-- vCardダウンロードボタン (連絡先をスマホに一括登録) -->
            <div class="pt-6">
                <!-- vCardファイルは別途作成が必要ですが、ボタンとして機能させます -->
                <a href="#" onclick="alert('vCard (連絡先ファイル)のダウンロード機能は、別途サーバーサイドでのファイル生成が必要です。')" class="w-full block text-center bg-primary-blue text-white py-3 rounded-lg font-bold shadow-lg hover:bg-blue-600 transition">
                    連絡先 (vCard) をダウンロード
                </a>
            </div>

        </main>
        
        <!-- 3. フッター -->
        <footer class="text-center pt-6 text-xs text-gray-400 border-t border-gray-100 mt-4">
            <p>&copy; 2024 栄本 真一朗 Business Profile. All Rights Reserved.</p>
        </footer>

    </div>
</body>
</html>
