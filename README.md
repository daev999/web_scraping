# Hacker News Top Story Scraper

A Python web-scraping project using **Requests** and **Beautiful Soup** to scrape the live Hacker News front page and find the story with the **highest number of upvotes**.

## What This Project Does

The program:

1. Sends a request to Hacker News.
2. Gets the page HTML.
3. Parses the HTML with Beautiful Soup.
4. Finds all article title containers.
5. Extracts each article title.
6. Finds the `<a>` inside each article and extracts its `href`.
7. Finds all article scores.
8. Converts scores such as `"89 points"` into integers such as `89`.
9. Finds the largest score.
10. Finds the index of that score.
11. Uses the same index to retrieve the matching article title and link.
12. Prints the title and link of the highest-upvoted story.

---

## Technologies Used

- **Python**
- **Requests** — downloads the live webpage.
- **Beautiful Soup 4** — parses and searches the HTML.

---

## How It Works

The overall workflow is:

```text
Hacker News
     ↓
requests.get()
     ↓
response.text
     ↓
BeautifulSoup
     ↓
Find article containers
     ↓
Extract titles + links + scores
     ↓
Find highest score
     ↓
Find its index
     ↓
Use that index to get the matching title + link
```

---

# 1. Import the Libraries

```python
from bs4 import BeautifulSoup
import requests
```

`requests` lets Python make an HTTP request to a website.

`BeautifulSoup` lets us parse the HTML and search through its elements.

---

# 2. Request Hacker News

```python
response = requests.get("https://news.ycombinator.com/news")
```

This sends a request to the Hacker News news page.

The response is stored in:

```python
response
```

We then get the HTML using:

```python
yc_web_page = response.text
```

So:

```text
Website
   ↓
requests.get()
   ↓
response
   ↓
response.text
   ↓
HTML
```

---

# 3. Parse the HTML

```python
soup = BeautifulSoup(yc_web_page, "html.parser")
```

This creates a Beautiful Soup object called:

```python
soup
```

`"html.parser"` tells Beautiful Soup that the document is HTML.

Once the HTML has been parsed, we can search it with Beautiful Soup.

---

# 4. Find the Article Containers

On the current Hacker News page, article titles are inside:

```html
<span class="titleline">
```

We find all of these with:

```python
articles = soup.find_all(name="span", class_="titleline")
```

We use `find_all()` because there are multiple articles.

Conceptually:

```text
soup
 ↓
find_all()
 ↓
all <span class="titleline"> elements
 ↓
articles
```

---

# 5. Create Lists for Titles and Links

```python
article_texts = []
article_links = []
```

`article_texts` will store the article titles.

`article_links` will store the URLs.

The lists are kept in the same order.

For example:

```text
Index       0          1          2
         ┌────────┬──────────┬─────────┐
Titles   │ Story A│ Story B  │ Story C │
Links    │ Link A │ Link B   │ Link C  │
         └────────┴──────────┴─────────┘
```

This matching index becomes important when we find the highest score.

---

# 6. Loop Through the Articles

```python
for article_tag in articles:
```

This goes through each article container one at a time.

Each article is stored temporarily in:

```python
article_tag
```

---

# 7. Get the Article Title

```python
text = article_tag.getText()
article_texts.append(text)
```

The article container contains the article title.

For example:

```html
<span class="titleline">
    <a href="https://example.com">
        Example Article
    </a>
</span>
```

Calling:

```python
article_tag.getText()
```

gets:

```text
Example Article
```

The title is then added to:

```python
article_texts
```

---

# 8. Get the Article Link

This is an important part of the project.

The HTML looks roughly like:

```html
<span class="titleline">
    <a href="https://example.com">
        Example Article
    </a>
</span>
```

The `href` belongs to the `<a>`, not the `<span>`.

Therefore this would not work:

```python
article_tag.get("href")
```

because `article_tag` represents the `<span>`.

Instead:

```python
link = article_tag.find("a").get("href")
```

This performs two jobs:

```text
article_tag
     ↓
find("a")
     ↓
find the <a> inside the span
     ↓
get("href")
     ↓
get the URL
```

Then:

```python
article_links.append(link)
```

stores the URL.

---

# 9. Find the Article Scores

Hacker News displays scores inside elements such as:

```html
<span class="score">
    89 points
</span>
```

We find all score elements with:

```python
soup.find_all(name="span", class_="score")
```

---

# 10. Convert Scores Into Numbers

The program uses this list comprehension:

```python
article_upvotes = [
    int(score.getText().split()[0])
    for score in soup.find_all(name="span", class_="score")
]
```

This may look complicated, so break it down.

Suppose the HTML contains:

```html
<span class="score">89 points</span>
```

### Get the text

```python
score.getText()
```

gives:

```text
89 points
```

### Split the text

```python
score.getText().split()
```

gives:

```python
["89", "points"]
```

### Take the first item

```python
score.getText().split()[0]
```

gives:

```text
"89"
```

### Convert it to an integer

```python
int("89")
```

gives:

```python
89
```

So the list comprehension turns something like:

```text
89 points
120 points
75 points
```

into:

```python
[89, 120, 75]
```

---

# 11. Find the Highest Number

```python
largest_number = max(article_upvotes)
```

If:

```python
article_upvotes = [89, 120, 75]
```

then:

```python
max(article_upvotes)
```

returns:

```text
120
```

So:

```python
largest_number
```

contains the highest number of upvotes.

---

# 12. Find the Index of the Highest Score

Knowing the highest number isn't enough.

We need to know **where it is in the list**.

```python
largest_index = article_upvotes.index(largest_number)
```

For:

```python
article_upvotes = [89, 120, 75]
```

the indexes are:

```text
Index:      0      1      2
           ↓      ↓      ↓
Upvotes:   89     120     75
                  ↑
             highest score
```

Therefore:

```python
largest_index
```

is:

```text
1
```

---

# 13. Why the Index Matters

The title, link, and score lists all follow the same order.

For example:

```text
Index       0          1          2
         ┌────────┬──────────┬─────────┐
Titles   │ Story A│ Story B  │ Story C │
Links    │ Link A │ Link B   │ Link C  │
Upvotes  │   50   │   120    │   80    │
         └────────┴──────────┴─────────┘
```

The highest score is `120`.

Its index is `1`.

Therefore:

```python
article_texts[1]
```

gives:

```text
Story B
```

and:

```python
article_links[1]
```

gives:

```text
Link B
```

This is how the program connects the highest score back to the correct article.

---

# 14. Print the Result

```python
print(article_texts[largest_index])
print(article_links[largest_index])
```

The first line prints the title.

The second line prints the link.

---

# Complete Code

```python
from bs4 import BeautifulSoup
import requests

response = requests.get("https://news.ycombinator.com/news")
yc_web_page = response.text

soup = BeautifulSoup(yc_web_page, "html.parser")

articles = soup.find_all(name="span", class_="titleline")

article_texts = []
article_links = []

for article_tag in articles:
    text = article_tag.getText()
    article_texts.append(text)

    link = article_tag.find("a").get("href")
    article_links.append(link)

article_upvotes = [
    int(score.getText().split()[0])
    for score in soup.find_all(name="span", class_="score")
]

largest_number = max(article_upvotes)
largest_index = article_upvotes.index(largest_number)

print(article_texts[largest_index])
print(article_links[largest_index])
```

---

# Important Beautiful Soup Lessons

## `find_all()`

Use `find_all()` when you want multiple matching elements:

```python
soup.find_all(name="span", class_="score")
```

Think:

```text
find_all()
    ↓
ALL matching elements
```

## `find()`

Use `find()` when you want one matching element.

In this project:

```python
article_tag.find("a")
```

means:

> Find the `<a>` inside this particular article container.

## `.getText()`

Use it to get the text inside an element:

```python
article_tag.getText()
```

## `.get()`

Use it to get an attribute from an element:

```python
article_tag.find("a").get("href")
```

Read it as:

```text
Find the <a>
     ↓
Get its href
```

---

# Important Lesson: Finding vs Getting

This project reinforces an important Beautiful Soup distinction.

```text
FIND THE ELEMENT
        ↓
find()
find_all()
select_one()
select()
        ↓
YOU NOW HAVE THE ELEMENT
        ↓
WHAT DO YOU WANT?
        │
        ├── TEXT
        │    ↓
        │  getText()
        │
        └── ATTRIBUTE
             ↓
           get("...")
```

For example:

```python
article_tag.find("a").get("href")
```

means:

```text
article_tag
     ↓
FIND the <a>
     ↓
GET its href
```

---

# Python List Lessons

This project also reinforces:

### `max()`

Finds the largest value:

```python
max(article_upvotes)
```

### `.index()`

Finds the position of a value:

```python
article_upvotes.index(largest_number)
```

Together:

```python
largest_number = max(article_upvotes)
largest_index = article_upvotes.index(largest_number)
```

This allows the programme to find the highest-scoring article and retrieve its matching title and link.

---

# Key Takeaways

- `requests.get()` retrieves the live Hacker News webpage.
- `response.text` gives us the returned HTML.
- `BeautifulSoup()` parses the HTML.
- `find_all()` finds multiple matching elements.
- `find()` can find a nested element.
- `.getText()` extracts text.
- `.get("href")` extracts an attribute value.
- The `<span class="titleline">` contains the article's `<a>`.
- The `href` belongs to the `<a>`, so we must find the `<a>` before getting `href`.
- `split()[0]` extracts the number from text such as `"89 points"`.
- `int()` converts the scraped score into a number.
- `max()` finds the largest score.
- `.index()` finds where that score occurs.
- The same index can be used across the title, link, and score lists because they maintain the same order.

---

# Core Pattern

The whole project can be remembered as:

```text
REQUEST
   ↓
GET HTML
   ↓
PARSE HTML
   ↓
FIND ARTICLES
   ↓
EXTRACT TITLES
   ↓
EXTRACT LINKS
   ↓
EXTRACT UPVOTES
   ↓
FIND HIGHEST UPVOTE
   ↓
FIND ITS INDEX
   ↓
USE INDEX TO GET TITLE + LINK
```

This project is a good example of turning messy HTML from a real website into structured Python data that you can analyse.
