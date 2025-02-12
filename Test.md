# Yeni Bakış Live News Updates

This page fetches and displays the latest news from [Yeni Bakış](https://yenibakisgazetesi.com/).

## Live News Updates

Fetching the latest headlines...

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Yeni Bakış Live News</title>
    <style>
        .news-item {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
        }
        .news-item img {
            width: 100px;
            height: auto;
            margin-right: 10px;
        }
        .news-content {
            max-width: 600px;
        }
        .news-title {
            font-size: 18px;
            font-weight: bold;
            margin: 0;
        }
        .news-intro {
            font-size: 14px;
            margin: 5px 0;
        }
    </style>
</head>
<body>
    <h1>Yeni Bakış Live News</h1>
    <div id="news-list">Loading...</div>

    <script>
        async function fetchNews() {
            const rssUrl = "https://yenibakisgazetesi.com/feed/";
            const response = await fetch(`https://api.rss2json.com/v1/api.json?rss_url=${rssUrl}`);
            const data = await response.json();
            
            const newsList = document.getElementById("news-list");
            newsList.innerHTML = "";
            
            data.items.slice(0, 5).forEach(item => {
                const newsItem = document.createElement("div");
                newsItem.classList.add("news-item");
                
                const thumbnail = document.createElement("img");
                thumbnail.src = item.thumbnail || "https://via.placeholder.com/100";
                
                const newsContent = document.createElement("div");
                newsContent.classList.add("news-content");
                
                const title = document.createElement("p");
                title.classList.add("news-title");
                title.innerHTML = `<a href="${item.link}" target="_blank">${item.title}</a>`;
                
                const intro = document.createElement("p");
                intro.classList.add("news-intro");
                intro.textContent = item.description.split(" ").slice(0, 20).join(" ") + "...";
                
                const readMore = document.createElement("a");
                readMore.href = item.link;
                readMore.target = "_blank";
                readMore.textContent = "Read more";
                
                newsContent.appendChild(title);
                newsContent.appendChild(intro);
                newsContent.appendChild(readMore);
                
                newsItem.appendChild(thumbnail);
                newsItem.appendChild(newsContent);
                newsList.appendChild(newsItem);
            });
        }

        fetchNews();
    </script>
</body>
</html>
```

## How to Use
1. Copy the above HTML code into an `index.html` file.
2. Open the file in a browser to see live updates from *Yeni Bakış*.
