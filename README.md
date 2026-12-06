# india-play
India Play Video Website
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>India Play - Video Streaming Platform</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background-color: #0f0f0f;
            color: #ffffff;
        }
        /* Header & Navbar */
        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 5%;
            background-color: #181818;
            position: sticky;
            top: 0;
            z-index: 100;
            border-bottom: 1px solid #2a2a2a;
        }
        .logo {
            font-size: 24px;
            font-weight: bold;
            color: #ff4b2b;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .logo span {
            color: #ffffff;
        }
        .search-bar {
            display: flex;
            width: 45%;
            max-width: 500px;
        }
        .search-bar input {
            width: 100%;
            padding: 10px 15px;
            border: 1px solid #333;
            border-radius: 20px 0 0 20px;
            background: #121212;
            color: #fff;
            outline: none;
        }
        .search-bar button {
            padding: 10px 20px;
            border: 1px solid #333;
            border-left: none;
            border-radius: 0 20px 20px 0;
            background: #222;
            color: #fff;
            cursor: pointer;
        }
        /* Categories */
        .categories {
            display: flex;
            gap: 10px;
            padding: 15px 5%;
            overflow-x: auto;
            background: #121212;
        }
        .cat-btn {
            padding: 8px 16px;
            border: none;
            border-radius: 8px;
            background: #272727;
            color: #fff;
            cursor: pointer;
            white-space: nowrap;
            transition: 0.2s;
        }
        .cat-btn.active, .cat-btn:hover {
            background: #ff4b2b;
        }
        /* Main Player Section */
        .player-section {
            padding: 20px 5%;
            display: none;
            background: #141414;
            border-bottom: 1px solid #2a2a2a;
        }
        .player-container {
            max-width: 900px;
            margin: 0 auto;
        }
        video {
            width: 100%;
            border-radius: 12px;
            background: #000;
            max-height: 500px;
        }
        .video-details {
            margin-top: 15px;
        }
        .video-details h2 {
            font-size: 20px;
            margin-bottom: 5px;
        }
        .video-details p {
            color: #aaa;
            font-size: 14px;
        }
        /* Video Grid */
        .video-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 20px;
            padding: 25px 5%;
        }
        .video-card {
            background: #181818;
            border-radius: 12px;
            overflow: hidden;
            cursor: pointer;
            transition: transform 0.2s;
        }
        .video-card:hover {
            transform: translateY(-5px);
        }
        .thumbnail {
            width: 100%;
            height: 165px;
            object-fit: cover;
            background: #252525;
        }
        .card-info {
            padding: 12px;
        }
        .card-title {
            font-size: 16px;
            font-weight: 600;
            margin-bottom: 6px;
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }
        .card-meta {
            font-size: 13px;
            color: #aaaaaa;
        }
        @media (max-width: 600px) {
            header {
                flex-direction: column;
                gap: 12px;
            }
            .search-bar {
                width: 100%;
            }
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">▶ India<span>Play</span></div>
        <div class="search-bar">
            <input type="text" id="searchInput" placeholder="Search videos..." onkeyup="filterVideos()">
            <button onclick="filterVideos()">Search</button>
        </div>
    </header>

    <div class="categories">
        <button class="cat-btn active" onclick="filterCategory('All', this)">All</button>
        <button class="cat-btn" onclick="filterCategory('Nature', this)">Nature</button>
        <button class="cat-btn" onclick="filterCategory('Animation', this)">Animation</button>
        <button class="cat-btn" onclick="filterCategory('Tech', this)">Tech & Sci-Fi</button>
    </div>

    <!-- Video Player -->
    <section class="player-section" id="playerSection">
        <div class="player-container">
            <video id="mainVideo" controls autoplay></video>
            <div class="video-details">
                <h2 id="playerTitle">Video Title</h2>
                <p id="playerMeta">Category • Views</p>
            </div>
        </div>
    </section>

    <!-- Video List -->
    <main class="video-grid" id="videoGrid"></main>

    <script>
        // Sample Videos (Aap apne MP4 video links yahan add kar sakte hain)
        const videos = [
            {
                title: "Big Buck Bunny - Official Short Film",
                category: "Animation",
                views: "1.2M views • 2 days ago",
                thumbnail: "https://peach.blender.org/wp-content/uploads/title_anouncement.jpg?x11217",
                url: "https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/BigBuckBunny.mp4"
            },
            {
                title: "Elephants Dream - Open Movie Project",
                category: "Tech",
                views: "850K views • 1 week ago",
                thumbnail: "
                
