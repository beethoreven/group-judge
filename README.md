# group-judge（小判官）

## 中文

小判官是一個 LINE 群組的每月整理工具：群組裡有人說「版規」就回版規，並且統計每個人有沒有發話，讓管理員每個月整理長期不說話的成員。這個 repo 本身不部署，只用 git submodule 把兩個子系統掛在一起；各子系統內部的設計與本機開發寫在它們自己的 README。

### 子系統

| 子系統 | Repo | 部署/產出 |
|---|---|---|
| `group-judge-backend/` | LINE bot 的 webhook 與後台 API（Flask + Postgres） | Render，資料庫是 Neon Postgres |
| `group-judge-web/` | 管理員用的網頁後台（純靜態，沒有 build step） | GitHub Pages |

### 系統說明

#### 小判官做什麼

| 誰、在哪裡 | 說什麼 | 小判官 |
|---|---|---|
| 任何人，群組裡 | 整則訊息是「版規」或「群組額外規範」（不必 tag） | 回對應的卡片 |
| 管理員，群組裡 tag 它 | 「本月移除清單」「正式整理群組」「整理完畢」 | 依序回後台設定好的公告 |
| 管理員，群組裡 tag 它 | 「準備離開」 | 接下來 10 分鐘內他離開群組不算異常 |
| 管理員，私訊 | 上面的指令、「本次統計期間加入成員」 | 預覽公告、回查詢結果 |
| 非管理員 | tag 它或私訊它 | 「請不要跟我說話」 |

它也會默默記下：誰在哪個月說了幾則（**不存訊息內容**）、誰加入與離開，並且對新成員回歡迎卡片、對黑名單上的人回警告卡片。

後台用 Google 帳號登入，只有管理員進得來。頁籤有：版規、待移除名單、訊息、成員、發話對照、未知發話、操作紀錄。待移除名單是「整理當月的前兩個完整月份裡沒有任何發話的人」；管理員可以手動增減，被拿掉的人進白名單。

#### 設計重點

**繞著 LINE 平台的限制設計。**

- 一個群組同時只能有一個官方帳號，所以小判官是取代原本的工具，不是並行。換上去的那一刻它誰都不認得，「發話對照」頁籤就是給這段過渡期人工對照用的。
- 推播到群組按人數計費，免費額度很快就用完，所以公告一律是「管理員在群組叫它、它回覆」，回覆不佔額度。
- 有些用戶端發的訊息 LINE 不附發話者。這種訊息只留時間與開頭 60 個字（一百天後刪除），讓管理員在「未知發話」頁籤指認。這是整個系統唯一存訊息內容的地方，是刻意的取捨：不存就完全沒有線索。

**資料庫一個月只能醒著有限的時數。** Neon 免費方案的資料庫閒置幾分鐘才會睡，每碰一次就醒一段時間。所以後端會估計這個月醒了多久：到了門檻就改成每個人每月只有第一則立刻寫，其他的先記在記憶體、晚點補寫。「有沒有發話」不受影響，只有則數會晚一點。陌生人私訊、群組裡說「版規」、不是管理員的帳號登入後台這類誰都能一直重複的事，不會每次都叫醒資料庫。

**用名字接上 LINE 帳號。** 從舊工具匯入的成員只有名字，沒有 LINE 帳號。小判官第一次看到某人說話（或被別人 tag）時，如果名單裡剛好有一筆還沒接上帳號、名字相同的資料，就把他的帳號接上去，匯入的加入時間與發話紀錄從此算他的。名字只差表情符號、全半形、大小寫也算相同；同名的有兩筆以上就不接，交給管理員在後台合併。

- 這是**刻意的取捨**：不這樣做，就得請四百多位成員各自配合一次才認得出人。
- 代價是名字相同不等於同一個人，可能接錯；接錯時，那一筆的加入時間與發話紀錄就跟著錯的帳號走。
- 降低風險的做法：同名就不接；管理員那幾筆不自動接，要在後台合併；管理員可以在後台合併、修正；有人拿到或失去管理員權限時，小判官會私訊案主；後台每個動作都有操作紀錄。

**管理員被異常踢出時示警。** LINE 的離開事件不分自己退出還是被踢，所以判斷的是「管理員事先沒說『準備離開』就離開了」。這時小判官會私訊每位管理員，並在群組 tag 所有人；推播被額度擋下的話，改用下一則訊息的回覆補上。

**誰算管理員。** 身分是管理員、而且不在黑名單的人；列入黑名單就同時失去後台與指令的權限。第一位管理員（案主）的身分、email 與黑名單，別人改不動。

**操作紀錄。** 後台每個會改資料的動作、每次登入、被擋下的後台操作都記下來。這張表只能新增，半年內的改不了也刪不掉，超過 180 天的自動清除。

#### 已知限制

- 換上小判官之前的發話它不知道，頭一兩次整理的名單會列多，要人工對照。
- 用名字接帳號可能接錯人（見上面）。
- 不是每一種 LINE 用戶端都會附發話者；沒附的訊息要靠管理員手動指認。
- 翻群的人如果先把小判官踢掉，就只剩私訊管理員這一步，而且管理員要先加小判官好友才收得到。

### 使用方式

**第一次拿到全部程式碼：**
```bash
git clone --recurse-submodules https://github.com/beethoreven/group-judge.git
```

**已經 clone 過，只是要把子模組抓齊：**
```bash
git submodule update --init --recursive
```

**更新某個子模組到它自己 repo 的最新版本：**
```bash
cd group-judge-web
git pull origin main
cd ..
git add group-judge-web
git commit -m "Update group-judge-web submodule pointer"
```

後端 `group-judge-backend` 是私人 repo，沒有權限的話只抓得到前端。

外層記的是每個子模組的某一個 commit，不是「最新版」。不做 `git add` 和 `commit`，別人 clone 下來拿到的還是舊版本。

### 上線 SOP

前端、後端、Google 登入三邊的網址要互相填進對方的設定，缺一條登入就會失敗，所以上線步驟寫在這裡。各子系統的本機開發見它們自己的 README。

**1. Neon（資料庫）**

1. 到 https://console.neon.tech/ 建一個專案，Region 選 **Singapore**（跟 Render 同一區，不然每次查詢都要多等一秒以上）。
2. 按 Connect，複製預設的連線字串（帶 `-pooler` 的那個）。這就是後端的 `DATABASE_URL`。
3. 資料表不用自己建：後端第一次連上時會自己建好，版規與各則訊息的預設內容也會一起寫進去。

**2. Render（後端）**

1. 到 https://dashboard.render.com/ 按 New → Web Service，選 `group-judge-backend` 這個 repo。
2. Region 選 **Singapore**，Instance Type 選 Free。
3. Build Command：`pip install -r requirements.txt`。Python 版本不用設，Render 會讀 repo 裡的 `.python-version`。
4. Start Command：`gunicorn --workers 1 --threads 8 --timeout 60 app:app`。只能開一個 worker：部分狀態記在行程的記憶體裡，開兩個就會有兩份。
5. Health Check Path：`/health`。
6. 環境變數照 `group-judge-backend` README 的環境變數表填。LINE 和 Google 的值還沒拿到可以先空著，服務照樣起得來，拿到後補上，Render 會自動重啟。

**3. Google Cloud Console（後台登入）**

1. 到 https://console.cloud.google.com/apis/credentials 按 Create Credentials → OAuth client ID，類型選「網頁應用程式」。
2. 「已授權的 JavaScript 來源」填 `https://<你的 GitHub 帳號或組織>.github.io`，只有網域，不含後面的 repo 路徑。重新導向 URI 不用填。本機測試請另外建一個 OAuth 用戶端給 `http://localhost:5173` 用，不要把 localhost 加進正式的用戶端。
3. 第一次用這個專案要先設 OAuth 同意畫面（External，填 App 名稱與聯絡 email）。發佈狀態是 Testing 時只有 Test users 登得進來：把管理員的 Google 帳號加進去，或直接按 Publish。
4. 拿到的 Client ID 填進 Render 的 `GOOGLE_CLIENT_ID`，下一步也要用。

**4. GitHub Pages（前端）**

1. 在 `group-judge-web/config.js` 填後端網址（Render 給的）和步驟 3 的 Client ID。
2. 後端網址如果跟 `index.html` 開頭 CSP 的 `connect-src` 不一樣，那裡也要改，否則前端連不到後端。
3. commit、push 之後，到 repo 的 Settings → Pages，Source 選「Deploy from a branch」，分支 `main`、資料夾 `/ (root)`。免費方案的 Pages 要求 repo 是公開的。
4. 把 `https://<帳號或組織>.github.io`（同樣只有網域）填進 Render 的 `ALLOWED_ORIGINS`。

**5. LINE Developers Console（小判官）**

1. 到 https://developers.line.biz/console/ 建一個 Provider，再建 Messaging API channel（會連帶建一個官方帳號）。
2. Basic settings 的 **Channel secret** 填進 Render 的 `LINE_CHANNEL_SECRET`。
3. Messaging API 分頁最下面按 Issue，產生 **Channel access token**，填進 `LINE_CHANNEL_ACCESS_TOKEN`。
4. Webhook URL 填 `https://<Render 網址>/line/webhook`，按 Verify，並打開 **Use webhook**。
5. 到 https://manager.line.biz/ 的官方帳號設定：打開「接受邀請加入群組或多人聊天室」，關掉「自動回應訊息」和「加入好友的歡迎訊息」（不關的話 LINE 自己也會回話）。
6. 每位管理員都要加小判官好友，才能私訊它預覽指令，它要通知管理員時也才發得到。

**6. 保活**

Render 免費方案閒置一陣子會睡著。用 https://cron-job.org/ 之類的服務，每 5～10 分鐘 GET 一次 `https://<Render 網址>/health`。這支不碰資料庫，不會把 Neon 叫醒。

**7. 驗證**

1. `curl https://<Render 網址>/health` 回 `{"ok":true}`，代表後端起來了。`/api/ready` 會列出每項設定有沒有填，以及現在跑的是哪個 commit。
2. 打開前端網址，用 `FIRST_ADMIN_EMAIL` 那個 Google 帳號登入，看得到版規。
3. 先開一個只有自己的測試群組，把小判官拉進去，打「版規」，應該會回一張卡片。
4. 在群組說過話之後，後台「成員」頁會出現你的 LINE 名稱。把那一筆的身分改成管理員、email 填你登入用的帳號，再到群組 tag 小判官說「整理完畢」，應該會回公告。

---

## English

Group Judge is a monthly housekeeping tool for one LINE group. It replies with the group rules when someone says the rules keyword, and it tracks whether each member has spoken, so admins can remove long-silent members every month. This repo is not deployed itself; it ties two subsystems together with git submodules. Each subsystem's internal design and local development are in its own README.

### Subsystems

| Subsystem | Repo | Deploys to |
|---|---|---|
| `group-judge-backend/` | LINE bot webhook and admin API (Flask + Postgres) | Render, with a Neon Postgres database |
| `group-judge-web/` | Admin dashboard (plain static site, no build step) | GitHub Pages |

### System Overview

#### What the Bot Does

| Who, where | Says | Bot |
|---|---|---|
| Anyone, in the group | A message that is exactly the rules or extra-rules keyword (no tag needed) | Replies with that card |
| An admin, tagging it in the group | The three housekeeping commands | Replies with the announcements set on the dashboard |
| An admin, tagging it in the group | "About to leave" | Leaving within the next 10 minutes is not treated as abnormal |
| An admin, in a private chat | The commands above, or "members who joined this period" | Previews the announcements, or answers the query |
| A non-admin | Tags it or messages it privately | "Please don't talk to me" |

It also quietly records who spoke how many times in which month (**no message content is stored**), and who joined and left. It sends a welcome card to newcomers and a warning card when someone on the blacklist joins.

The dashboard uses Google sign-in, and only admins can get in. Its tabs are: Rules, Removal List, Messages, Members, Speaking Check, Unknown Senders, and Activity Log. The removal list is "everyone who did not speak at all in the two full months before the housekeeping month". Admins can add or drop people by hand, and anyone dropped goes on the whitelist.

#### Key Design Decisions

**Built around LINE platform limits.**

- A group can have only one official account at a time, so the bot replaces the previous tool rather than running beside it. At switch-over it knows nobody; the Speaking Check tab exists for manual comparison during that transition.
- Pushing a message to a group is billed per member, and the free quota runs out fast. So every announcement is "an admin calls the bot in the group and it replies"; replies do not use the quota.
- LINE does not attach the sender for messages from some clients. For those messages the bot keeps only the time and the first 60 characters (deleted after 100 days), so admins can identify the sender in the Unknown Senders tab. This is the only place the system stores message content, and it is a deliberate trade-off: without it there would be no clue at all.

**The database may only be awake a limited number of hours per month.** Neon's free-tier database sleeps only after a few idle minutes, and every touch keeps it awake for a while. So the backend estimates how long it has been awake this month. Past a threshold, only each member's first message of the month is written immediately; the rest are kept in memory and written later. "Did this person speak" stays correct; only the counts lag a little. Things anyone can keep repeating, such as private messages from strangers, the rules keyword in the group, or a non-admin account trying to sign in, do not wake the database every time.

**Linking LINE accounts by name.** Members imported from the old tool have only names, no LINE account. The first time the bot sees someone speak (or sees them tagged), if exactly one unlinked record has the same name, it links their account to that record, and the imported join date and speaking history become theirs. Names that differ only in emoji, full-width or half-width characters, or letter case count as the same. If two or more records share the name, it does not link and leaves the merge to an admin on the dashboard.

- This is a **deliberate trade-off**: without it, the bot could recognise people only if each of the 400-plus members did something first.
- The cost is that the same name does not prove the same person, so a link can be wrong. A wrong link carries that record's join date and speaking history to the wrong account.
- What limits the risk: no link when names are shared; admins' records are never linked automatically and must be merged on the dashboard; admins can merge and correct records there; the bot messages the owner whenever someone gains or loses admin rights; and every dashboard action is in the activity log.

**Alerting when an admin is kicked out.** LINE's leave event does not say whether someone left or was kicked, so the bot checks whether an admin left without first saying "about to leave". If so, it messages every admin privately and tags everyone in the group. If the group push is refused for lack of quota, it says the same thing in its reply to the next message.

**Who counts as an admin.** Someone whose role is admin and who is not on the blacklist; blacklisting an admin also takes away access to the dashboard and the bot's commands. Nobody else can change the first admin's (the owner's) role, email, or blacklist flag.

**Activity log.** Every dashboard action that changes data, every sign-in, and every refused dashboard request is recorded. The table only accepts new rows; rows younger than six months cannot be changed or deleted, and rows older than 180 days are cleared automatically.

#### Known Limitations

- The bot knows nothing about messages from before it joined, so the first one or two removal lists include too many people and need manual checking.
- Linking by name can attach the wrong person (see above).
- Not every LINE client attaches the sender; those messages have to be identified by an admin.
- If whoever takes over the group kicks the bot first, only the private alert to admins remains, and admins receive it only if they have added the bot as a friend.

### Usage

**Getting all the code for the first time:**
```bash
git clone --recurse-submodules https://github.com/beethoreven/group-judge.git
```

**Already cloned, just need the submodules:**
```bash
git submodule update --init --recursive
```

**Updating a submodule to the latest version of its own repo:**
```bash
cd group-judge-web
git pull origin main
cd ..
git add group-judge-web
git commit -m "Update group-judge-web submodule pointer"
```

The backend, `group-judge-backend`, is a private repo; without access you only get the frontend.

This repo records one specific commit of each submodule, not "the latest". Without the `git add` and `commit`, anyone who clones still gets the old version.

### Setup Guide

The frontend, the backend, and Google sign-in each need the others' addresses in their settings, and missing any one of them breaks sign-in, so the go-live steps live here. For local development, see each subsystem's README.

**1. Neon (database)**

1. Create a project at https://console.neon.tech/ and choose the **Singapore** region (same as Render; otherwise every query waits an extra second or more).
2. Click Connect and copy the default connection string (the one with `-pooler`). This is the backend's `DATABASE_URL`.
3. You do not create tables yourself: the backend creates them on first connection and writes the default rules and messages too.

**2. Render (backend)**

1. At https://dashboard.render.com/ click New → Web Service and pick the `group-judge-backend` repo.
2. Region **Singapore**, Instance Type Free.
3. Build Command: `pip install -r requirements.txt`. No Python version setting is needed; Render reads `.python-version` from the repo.
4. Start Command: `gunicorn --workers 1 --threads 8 --timeout 60 app:app`. Only one worker is allowed: some state lives in process memory, and two workers would mean two copies.
5. Health Check Path: `/health`.
6. Fill in the environment variables from the table in the `group-judge-backend` README. The LINE and Google values can stay empty until you have them; the service still starts, and Render restarts it when you add them.

**3. Google Cloud Console (dashboard sign-in)**

1. At https://console.cloud.google.com/apis/credentials click Create Credentials → OAuth client ID, type "Web application".
2. Under "Authorized JavaScript origins" enter `https://<your GitHub account or organization>.github.io`, the domain only, without the repo path. No redirect URI is needed. For local testing, create a separate OAuth client for `http://localhost:5173`; don't add localhost to the production client.
3. The first time you use the project, set up the OAuth consent screen (External, an app name and a contact email). While the publishing status is Testing, only Test users can sign in: add the admins' Google accounts, or click Publish.
4. Put the Client ID in Render's `GOOGLE_CLIENT_ID`; the next step needs it too.

**4. GitHub Pages (frontend)**

1. In `group-judge-web/config.js`, fill in the backend address (from Render) and the Client ID from step 3.
2. If the backend address differs from `connect-src` in the CSP at the top of `index.html`, change it there too, or the frontend cannot reach the backend.
3. Commit and push, then in the repo's Settings → Pages set Source to "Deploy from a branch", branch `main`, folder `/ (root)`. Pages on the free plan requires a public repo.
4. Put `https://<account or organization>.github.io` (again, the domain only) in Render's `ALLOWED_ORIGINS`.

**5. LINE Developers Console (the bot)**

1. At https://developers.line.biz/console/ create a Provider, then a Messaging API channel (this also creates an official account).
2. Put the **Channel secret** from Basic settings in Render's `LINE_CHANNEL_SECRET`.
3. At the bottom of the Messaging API tab, click Issue to get a **Channel access token**, and put it in `LINE_CHANNEL_ACCESS_TOKEN`.
4. Set the Webhook URL to `https://<Render address>/line/webhook`, click Verify, and turn on **Use webhook**.
5. In the official account settings at https://manager.line.biz/, allow the account to join groups and multi-person chats, and turn off auto-reply messages and the greeting message (otherwise LINE replies on its own too).
6. Every admin must add the bot as a friend, so they can preview commands in a private chat and receive its alerts.

**6. Keep-alive**

Render's free plan sleeps after a period of no traffic. Use a service such as https://cron-job.org/ to GET `https://<Render address>/health` every 5–10 minutes. That endpoint does not touch the database, so it does not wake Neon.

**7. Verify**

1. `curl https://<Render address>/health` should return `{"ok":true}`, which means the backend is up. `/api/ready` shows whether each setting is filled in and which commit is running.
2. Open the frontend and sign in with the `FIRST_ADMIN_EMAIL` Google account; you should see the rules.
3. Create a test group with only yourself, add the bot, and type the rules keyword; it should reply with a card.
4. After you have spoken in the group, your LINE name appears on the dashboard's Members tab. Set that record's role to admin and its email to the account you sign in with, then tag the bot in the group with the "housekeeping done" command; it should reply with the announcement.
