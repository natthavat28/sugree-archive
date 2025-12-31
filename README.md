# 🐦 The Ultimate Sugree Tweet Archive

Yo! Welcome to the repo. 👋

**HEADS UP:** The data files are massive (over 100MB each), and GitHub actually choked on them. 💀

So, I hosted the actual files on **Google Drive**. You can grab them directly from the link below.

---

## 📥 DOWNLOAD THE DATA

👉 **[CLICK HERE TO ACCESS THE GOOGLE DRIVE FOLDER](https://drive.google.com/drive/folders/1huTSsCPo0AcWkiWaJimOW5SHr28Thsfn?usp=drive_link)** 👈

---

## 📂 What's Inside the Drive?

Once you click that link, you'll see 3 files. Grab the one that fits your vibe:

* **`sugree.csv`**
    * Classic spreadsheet style. Open it in Excel, Google Sheets, or pandas if that's your thing.
* **`sugree.json`**
    * The raw data, minified. It's super compact and perfect if you're writing a script to parse it fast.
* **`sugree-beauty.json`**
    * The "pretty" version. Easy to read with your human eyes if you just wanna scroll through the code.

---

## 🧐 The Data Deets

Even though the files are on Drive, here is the documentation on what the fields actually mean (so you don't get lost):

| Field | What it is |
| :--- | :--- |
| `id` | The unique ID for the tweet. |
| `conversation_id` | ID to track the whole convo thread. |
| `created_at` | When it happened (Date + Time + Offset). |
| `date` / `time` | Just the date or just the time, split up for ya. |
| `timezone` | Timezone info (usually +0700 BKK). |
| `user_id` / `username` | It's sugree (ID: 9139302). |
| `tweet` | **The main content!** What he actually said. 🗣️ |
| `language` | Language code (e.g., `en`, `th`, `und`). |
| `mentions` | List of people tagged in the tweet. |
| `urls` | Any links shared. |
| `photos` | Links to images if attached. |
| `replies_count` | How many people replied. |
| `retweets_count` | How many RTs it got. |
| `likes_count` | The ❤️ count. |
| `hashtags` | Any #tags used. |
| `link` | Direct URL to the tweet on X/Twitter. |
| `retweet` | `true` if he retweeted someone, `false` if it's original. |
| `reply_to` | Info if he was replying to someone specific. |
| `geo` / `near` / `place` | Location stuff (if he turned it on). |

---

## 🚀 How to Use

1.  Hit the Drive link above.
2.  Download the format you need (CSV or JSON).
3.  Load it up in Python, R, Excel, whatever.
4.  Find some cool insights!

**Example JSON snippet:**
```json
{
  "date": "2012-12-12",
  "tweet": "121212@london",
  "likes_count": 295,
  "link": "[https://twitter.com/sugree/status/278906265063813120](https://twitter.com/sugree/status/278906265063813120)"
}