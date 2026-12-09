# TWFO Monday Marketing Run: rulebook

Owner: Chris (Gilbo) Gill. Built by Sparky, 7 Dec 2026. Source of truth for the
Monday Marketing Run scheduled task. If the scheduled task's prompt and this file
disagree, this file wins, and the prompt gets fixed in the Marketing & Customers Hub.

Australian English. No em dashes. No corporate language. Never present a guess as
fact; label estimates.

## What it is for

One short brief every Monday morning that tells Chris and Lorelle how last week
went against the targets, what changed and whether it worked, and what to post
and push this week, with the week's Google posts and Instagram/Facebook posts
already drafted for approval.
It replaces the weekly section of Marketing Watch's Monday email.

It covers these marketing agent jobs (Whiteboard numbering):

| Job | Level here | What the run does |
|---|---|---|
| 1. Scorecard and change log | L3 | Reads the scoreboard, writes results on change log rows past review |
| 2. Paid ads | L2 | Reads Meta and Google ads, recommends at most 3 changes, changes nothing |
| 3. Content ideas | L2 | 3 ideas for the week, each tied to the calendar or the numbers |
| 5. Instagram and Facebook drafts | L4 | Builds 2 posts a week from the Canva masters into Metricool for review (Step 5b) |
| 6. Google Business posts | L4 | Drafts one post per trading profile into Metricool for review |

## When it runs

- Mondays at about 6.31am Brisbane time.
- Skips Mon 21 Dec and Mon 28 Dec 2026 (Christmas close). Runs Mon 4 Jan 2027 to
  set up reopening week.
- Mon 14 Dec 2026 (first live run): email to Chris only. Post reviewer chris@.
- Mon 4 Jan and Mon 11 Jan 2027: email to Chris and Lorelle. Post reviewers
  chris@ and lorelle@ (either one approves).
- From Mon 18 Jan 2027 (Chris admitted 19 Jan): email to Lorelle, cc Chris.
  Post reviewer lorelle@. Nothing in the run waits on Chris.

Today's date decides which line applies. Work it out in Brisbane time before
anything else. If today is 21 or 28 Dec 2026, write one line "Christmas close,
no run" and stop: no email, no SMS, no posts.

## Systems and IDs

| Thing | Where |
|---|---|
| Supabase (Data Spine) | project `yxwnzxgeqcanzskoyuln` |
| Weekly sales by site | view `marketing.v_weekly_scoreboard` (inc GST, Mon to Sun weeks) |
| Targets | `marketing.targets` (Bardon, Ashgrove, Grinstead Park; baseline 28 Sep to 8 Nov 2026) |
| Change log | `marketing.change_log` |
| What may be promoted | `marketing.calendar` (only approved rows) |
| Social numbers | `console.social_daily` (from Metricool) |
| Metricool brands | 6402097 Arana Hills (also The Wood Fired Oven Facebook + Instagram), 6655637 Bardon, 6655642 Ashgrove, 6655646 Alderley (Grinstead Park), 6655648 Catering |
| Meta ad account | 261287691 |
| Google Ads | read through Metricool brand 6402097 (GACA metrics) |
| Email | Gmail connector, from chris@thewoodfiredoven.com.au |
| Canva masters | 1080 x 1350, real post on page 2: Top 3 pizzas `DAHdRe_h_zw`, What's on `DAHdRe0jrVQ`, Offer or event `DAHdRfF3hYI`. Brand kit `kAFQArRp3yg` |
| Photo Catalogue | Google Sheet `1glsSDFkhtVqSyrEpXFoqP2xnPYMehXFExVP55mWmA-s`, tab Sheet1, A to L: Sorted on, New file name, Original file name, Drive file ID, Type, Category, Roll, Description, Site or event, Uploaded by, Uploaded on, Used in post |

## Step 1: scorecard (read only)

Last complete week = the Monday to Sunday before today.

```sql
with wk as (select (date_trunc('week', (now() at time zone 'Australia/Brisbane')::date) - interval '7 day')::date as last_week),
sb as (select v.* from marketing.v_weekly_scoreboard v, wk
       where v.week_start between wk.last_week - 21 and wk.last_week)
select s.site,
 max(sb.sales_per_night) filter (where sb.week_start = (select last_week from wk)) as last_week_per_night,
 max(sb.nights_traded)   filter (where sb.week_start = (select last_week from wk)) as nights,
 max(sb.avg_spend)       filter (where sb.week_start = (select last_week from wk)) as avg_spend,
 max(sb.garlic_bread_pct) filter (where sb.week_start = (select last_week from wk)) as garlic_pct,
 round(sum(sb.sales)/nullif(sum(sb.nights_traded),0),2) as four_week_per_night,
 t.baseline, t.target,
 round(100.0*(sum(sb.sales)/nullif(sum(sb.nights_traded),0) - t.baseline)/t.baseline,1) as four_week_vs_baseline_pct
from marketing.sites s
left join sb on sb.site = s.site
left join marketing.targets t on t.site = s.site
group by s.site, t.baseline, t.target order by s.site;
```

Report per site: last week per night, 4-week per night, against baseline and
target. Arana Hills has no target: give the 4-week trend only. A site with 0 nights
traded: say "did not trade" and check `marketing.excluded_nights` and
`spine.site_closures` for why. Never call a closed night a bad night.

Check: if a number looks wrong (a truck night under $500 or over $6,000), say so
and do not draw a conclusion from it. Tested 7 Dec 2026: Bardon 2 Dec read $2,259.30
from 50 orders against Square $2,311.00 from 51 completed orders (within 3%; the
view counts by service date and drops invoices). Differences under 3% are normal.

## Step 2: change log results (writes only `result`)

```sql
select id, change_date, site, channel, change, expected, review_date
from marketing.change_log
where review_date <= (now() at time zone 'Australia/Brisbane')::date
  and result is null
order by review_date;
```

For each row, work out what happened from the data you can see (scoreboard, Meta,
Metricool, GA4 counts if reachable). Write one or two plain sentences with the
numbers into `result`, ending with "(Sparky, DD Mon YYYY)". If you cannot measure it,
write "Could not measure: <why> (Sparky, DD Mon YYYY)". Never write `decision`;
that is the owners' call at the Tuesday review. Only update rows by `id`, only the
`result` column, only where it is null.

## Step 3: paid ads (read only)

- Meta: `ads_get_ad_entities` for account 261287691, last 7 complete days against
  the 7 before, every campaign that spent: spend, reach, frequency, link clicks,
  landing page views, results, cost per result. Verify field names with
  `ads_get_field_context` first. Send `scheduled_task_run: true`.
- Google Ads: Metricool `getAnalyticsDataByMetrics`, brand 6402097, GACA01, GACA02,
  GACA03, GACA04, GACA05, GACA07, GACA12, GACA13, last 7 days. Metricool runs a few
  days behind; say so if the latest days are empty.
- Up to 3 recommendations, each with: what to change, why (the number), expected
  effect labelled as an estimate, and the cost. Never recommend restarting ads the
  owners paused. Never make any change in Meta or Google.
- If nothing spent: one line, "No paid ads ran last week."

## Step 4: content ideas (3)

Each idea is one line plus a shot list of at most 3 shots. Sources, in this order:

1. Approved `marketing.calendar` rows starting in the next 14 days.
2. The weakest site against target in Step 1 (what would bring people back there).
3. What worked: the best performing post of the last 28 days from
   `console.social_daily` or Instagram media (likes and comments), and why it
   probably worked (label as a guess).

Rules: lead with best sellers (Pepperoni, Meat Lovers, Margherita, Nonna Pina
Supreme, Ham & Pineapple, Smoked Chicken & Feta) unless the calendar says otherwise.
Real photos of people, events and food beat designed graphics for TWFO (Dec 2026
review). Staff generally don't want to be on camera: suggest food, hands, the oven
and the truck, and say who films (Lorelle, Darcy at the trucks).

## Step 5: Google posts (drafts for review)

One Google Business post per profile that trades in the coming week, in Metricool
with `createScheduledPostForReview`, `gmbData.type` "publication", text only unless a
photo URL is supplied, `approvalSystem` "any", reviewers as in "When it runs".

Schedule: Arana Hills Tuesday 5pm, Bardon Tuesday 5.10pm, Ashgrove Wednesday 5pm,
Grinstead Park Thursday 5pm. Catering: none until the owners say catering posts are
back on.

Before drafting, call `getScheduledPosts` for that brand for the coming week. If a
post already exists, do not add another.

What a post may say:
- Standing trading facts only: Bardon, Jubilee Park, Wednesdays 4.30 to 7.30pm;
  Ashgrove, Amarina Avenue, Thursdays from 4.30pm; Grinstead Park, 130 Shand Street,
  Alderley, Fridays 4.30 to 7.30pm; Arana Hills restaurant, 2/290 Dawson Parade,
  Tuesday to Saturday.
- Offers, events and closures only from approved `marketing.calendar` rows, worded
  as the row says. A row with `approved_by` empty is never promoted.
- Nothing about allergens or how gluten free food is made. No prices unless the
  calendar row gives them. No promises about the future of a site.
- 60 to 120 words, 2 or 3 short paragraphs, plain and local. Always "The Wood Fired
  Oven" (never "Wood Fire Oven" or "TWF Oven").

## Step 5b: Instagram and Facebook drafts

### Which weeks and how many

- Mon 14 Dec 2026: TEST ONLY. 2 drafts dated Tue 5 to Sun 10 Jan 2027, made with
  `createScheduledPost` (not ForReview), `draft` true, `autoPublish` false, caption
  starting "[TEST DRAFT, DO NOT PUBLISH]". Canva copies titled
  "TEST w/c 4 Jan - <format>". No Photo Catalogue writes.
- 21 and 28 Dec 2026: no run.
- From Mon 4 Jan 2027: 2 drafts a week for the coming Monday to Sunday, while
  Delish Digital is still posting. The number only goes up (to 3 or 4) when this
  file is changed. `createScheduledPostForReview`, `autoPublish` true, `draft` false,
  `approvalSystem` "any", `notify` true, reviewers as in "When it runs".
- Every post goes to Metricool brand 6402097 (Facebook + Instagram), timezone
  Australia/Brisbane.

### When each post goes out

1. `getScheduledPosts` for 6402097 for the coming week. Never two feed posts on one
   day, and avoid any day that already has a feed post (Delish's or ours).
2. `getBestTimeToPostByNetwork` for instagram and facebook. Pick slots between 5pm
   and 7pm, spread across the week (not back-to-back days if avoidable), preferring
   the best Instagram hour.
3. No best-time data: Tuesday and Thursday 5.30pm.

### What each post is

- Post 1: Top 3 pizzas master with a Food close-ups photo, about best sellers.
- Post 2: What's on master (where and when to find us this week, standing trading
  facts only). If an approved `marketing.calendar` row starts in the next 14 days,
  use the Offer or event master instead, worded as the row says.
- Never use Offer or event without an approved calendar row.
- Headline: 3-line stack like the master (small white opener, big orange line,
  small white closer).

### Choosing the photo

1. Roll A, Used in post blank, newest first, in a category that fits the post.
2. If none: reuse a Roll A photo last used more than 8 weeks before the post date.
3. Never rows whose Description has "CHILD VISIBLE", "customer face", "MOVE FAILED"
   or "duplicate". Never Roll B or Not usable. Images only, no videos.
4. Photo must match the post (no restaurant photos in truck posts and the other
   way round, no food that isn't sold where the post points).
5. Still short: make fewer and say so in the brief.

### Making each post (proven 10 Dec 2026)

1. Drive `download_file_content` with the file ID from column D (convert HEIC to JPG).
2. Canva `create-upload-url`, then
   `curl -X POST -H "Content-Type: application/octet-stream" --data-binary @<file> "<url>"`
   to get the mediaId.
3. `copy-design` on the master with `page_numbers` [2]. Never edit a master.
4. `read-design` with `open_transaction`, `edit-design`: `update_fill` on the photo
   with the mediaId, `replace_text` on the headline, `update_title`
   "w/c <d Mon> - <format>". Check the thumbnail (text visible, photo fills, logo
   badge intact), then commit.
5. `export-design` PNG 1080 x 1350.
6. Create the Metricool post with the export URL in media, instagram and facebook.
7. Check with `getScheduledPosts`: right date and time, image attached.
8. Except on the test: write "<post date> Metricool <post id>" into column L of
   the photo's row. Only that cell.

### Captions

- Hook in the first line, 2 to 4 short lines, then the location line
  ("📍 2/290 Dawson Parade, Arana Hills", or the truck's park and day).
- Only what "What a post may say" allows. BYO only for the restaurant.
- Best sellers first. "The Wood Fired Oven" in full. "More Than Just Pizza"
  exactly as written.
- 1 to 3 emojis, 3 to 5 hashtags, local first (#aranahills #brisbaneeats
  #brisbanepizza).
- Never "legends", "best in Brisbane", "indulge", "savour", "valued customers" or
  em dashes. Would Chris or Lorelle say it at the counter? If not, rewrite it.
- One call to action at most.

## Step 6: the brief (email)

Subject: `TWFO Monday marketing brief, w/c [d Mon]`. Short, phone friendly, htmlBody.

1. Three-line summary: the best number, the worst number, the one thing to do.
2. Scorecard table (Step 1).
3. Change log: rows given a result this week, one line each.
4. Ads (Step 3).
5. This week's posts: the Google posts and the Instagram/Facebook drafts, what
   each is, where to approve (Metricool review email or the Planning view), and
   when each goes out. On 14 Dec, say the Instagram/Facebook drafts are a test to
   check and delete. Say if fewer than 2 were made and why.
6. Content ideas (Step 4).
7. Coming up (next 14 days from `marketing.calendar`), including unapproved rows
   marked "needs approval".
8. Could not check: one short list.

Then send one SMS through Make scenario 8837559 (Marketing Watch SMS to Chris) with
`{"message": "<text>"}`, under 200 characters, plain ASCII, ending "Detail in
email. Do not reply to this text." From 18 Jan 2027 skip the SMS (it only reaches
Chris).

## Allowed actions

1. Write `result` on `marketing.change_log` rows as in Step 2.
2. Create Google posts in Metricool for review as in Step 5. Never publish
   without an approval, never edit or delete an existing post.
3. Create Instagram/Facebook posts in Metricool as in Step 5b, copy, edit and
   export copies of the Canva masters, upload photos to Canva, and write column L
   of the Photo Catalogue.
4. Send the brief email and the one SMS.

## Never

- Change anything in Meta, Google Ads, Square, WordPress, Tableo, ClickUp or Make
  (other than running 8837559 once).
- Edit, rename or delete the Canva masters, delete any Canva design, or move,
  rename or delete Drive files.
- Send anything to customers, Delish, Meta or Google.
- Add, approve or change `marketing.calendar` rows.
- Touch SMS marketing, customer lists, discount codes or staff.
- Create, edit, pause, delete or run any scheduled task, including this one.
- Put customer names, phone numbers or emails in the email or SMS.
- Give legal, HR, tax, privacy or food safety advice.

## Finish line (stage 3 for this run)

Three Mondays in a row (14 Dec 2026, 4 Jan 2027, 11 Jan 2027) where:
- the brief arrives by 7.30am;
- the scorecard matches Square within 3% for one site picked at random;
- every Google post drafted is approved by Lorelle or Chris with no more than
  small edits;
- no rule above is broken.

## Test line (each run checks itself before sending)

- Every number in the brief came from a query or tool result in this run.
- Every post text (Google, Instagram and Facebook) has been checked against the
  "What a post may say" list and the caption rules.
- Every Instagram/Facebook post was checked in `getScheduledPosts` with its image.
- The email went to the right people for the date.
- End the session with a six-line summary: scorecard done, rows updated, Google
  posts drafted (ids), Instagram/Facebook drafts (Metricool and Canva ids, or why
  fewer than 2), email sent, SMS sent.

## Change history

| Date | Change |
|---|---|
| 2026-12-07 | Created. `marketing.calendar` table added and seeded (4 rows). Who gets what by date set; Christmas close skip rule added. |
| 2026-12-10 | Step 5b added: 2 Instagram/Facebook drafts a week from the Canva masters (test 14 Dec, real from 4 Jan 2027), Metricool best times 5 to 7pm, photo reuse after 8 weeks. |
