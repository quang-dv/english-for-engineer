# English for Engineers

From A1 to C2

Volume 3 - Advanced Engineering English (B2 -> C1)

# Chapter 31: Incident Reports and Postmortems

**Level:** B2

## Chapter Goal

Bạn sẽ dùng **Incident Reports and Postmortems** để xử lý tình huống kỹ thuật ở mức B2: timeline, impact, root cause, action items.

## 1. Concept - Hiểu bản chất

Incident report giống debug trace cho tổ chức: timeline + impact + root cause + prevention.

Với engineer, câu tiếng Anh không phải câu mẫu để học thuộc. Nó là một object có structure, state, relation và expected output. Khi viết hoặc nói, hãy debug câu như debug code: thiếu subject, sai verb, sai tense, sai scope, sai tone.

## 2. Programming Analogy

```text
Technical thinking        -> English thinking
state / runtime           -> tense / time context
permission / constraint   -> modal verbs
if statement              -> conditional sentence
system log                -> passive/process description
architecture diagram      -> structured explanation
design decision           -> argument + trade-off
```

## 3. Mindmap

```text
Incident Reports and Postmortems
|-- Concept
|-- Grammar / Pattern
|-- Engineering Use Cases
|   |-- React
|   |-- Git
|   |-- API
|   `-- Docker
|-- Speaking / Shadowing
|-- Reading / Writing
|-- Exercises / Answers
`-- Checklist
```

## 4. Formula / Pattern

**Core language:** past perfect, passive voice, cause-effect connectors

```text
Context + Pattern + Technical Detail = Professional English

Past/Current/Future context
+ action or state
+ reason, impact, risk, or next step
```

## 5. ASCII Illustration

```text
+----------+     +----------+     +------------+     +-----------+
| Context  | --> | Pattern  | --> | Tech Detail| --> | Outcome   |
+----------+     +----------+     +------------+     +-----------+
 time/tone        grammar          React/API/etc      clear action
```

## 6. Normal Examples

- I finished the task yesterday.
- I am working on the issue now.
- We should discuss the risk before release.
- If the test fails, we need to check the logs.
- The document explains the setup process.

## 7. Engineering Examples

- **React:** The page had crashed before the hotfix was deployed.
- **Git:** The rollback was prepared after the failed release.
- **API:** The API had timed out before alerts fired.
- **Docker:** The container had restarted multiple times before mitigation.

## 8. Common Patterns

```text
I found ... because ...
I am currently working on ...
We should ... because ...
If ..., then ...
The system is designed to ...
The main trade-off is ...
```

## 9. Shadowing

Đọc to 3 lần. Chú ý stress, ending sound, và nhịp câu. Không đọc từng từ rời rạc.

- I found the issue after checking the logs.
- We should reduce the scope to protect the deadline.
- If the API returns an error, the UI shows a fallback message.
- The service was deployed after the tests passed.
- The main risk is operational complexity.

## 10. Speaking

Nói 90 giây theo khung:

```text
Context: I am working on ...
Problem: The main issue is ...
Analysis: I think this happens because ...
Decision: We should ...
Next step: I will ...
```

## 11. Reading

Read the paragraph and identify context, action, impact, and next step.

> Yesterday, the team deployed a new version of the dashboard. After deployment, the API latency increased because one endpoint made too many database calls. The frontend showed loading states correctly, but users had to wait longer than expected. The team decided to add caching and monitor the endpoint for 24 hours.

Questions:

1. What changed yesterday?
2. Why did latency increase?
3. What did the team decide to do next?

## 12. Writing

Write a short incident report.

Use this structure:

```text
Context: ...
Details: ...
Risk or impact: ...
Decision or next step: ...
Request, if needed: ...
```

## 13. Exercises

A. Fix the sentences.

1. Yesterday I fix the bug.
2. The API return errors when token expired.
3. We should to update the documentation.

B. Complete the sentences.

1. If the container fails, ...
2. We should reduce scope because ...
3. The endpoint was changed because ...

C. Translate into English.

1. Hôm qua tôi đã sửa lỗi đăng nhập.
2. Nếu API trả về 401, UI sẽ hiển thị thông báo lỗi.
3. Chúng ta nên viết tài liệu trước khi release.

## 14. Answers

A.

1. Yesterday I fixed the bug.
2. The API returns errors when the token expires.
3. We should update the documentation.

B. Suggested answers:

1. If the container fails, we should check the logs first.
2. We should reduce scope because the deadline is at risk.
3. The endpoint was changed because mobile clients needed more data.

C.

1. Yesterday I fixed the login bug.
2. If the API returns 401, the UI will show an error message.
3. We should write documentation before the release.

## 15. Common Mistakes

- Sai tense khi nói report: `Yesterday I fix`. Đúng: `Yesterday I fixed`.
- Dùng `should to`. Đúng: `should update`, không có `to` sau should.
- Viết quá dài nhưng thiếu decision hoặc next step.
- Dịch trực tiếp từ tiếng Việt làm tone quá gắt: `You must fix this now` nên đổi thành `Could you take a look at this today?` nếu không phải lệnh bắt buộc.

## 16. Flashcards

| Front | Back |
| --- | --- |
| impact | ảnh hưởng đến user/system/business |
| root cause | nguyên nhân gốc |
| trade-off | đánh đổi giữa các lựa chọn |
| mitigation | hành động giảm rủi ro |
| rollout | triển khai dần |

## 17. Checklist

- Tôi hiểu concept chính của chương.
- Tôi có thể dùng pattern trong tình huống React, Git, API hoặc Docker.
- Tôi có thể viết một update có context, impact và next step.
- Tôi đã đọc shadowing ít nhất 3 lần.
- Tôi đã làm bài tập và kiểm tra đáp án.
<!-- ADVANCED_EXPANSION_START -->
## Advanced Expansion - Vocabulary, Grammar, Idioms, Long Writing

**Mục tiêu chương này:** học 50 từ/cụm nâng cao, 25 từ/cụm chuyên ngành, luyện grammar nâng cao, idioms, viết đoạn dài và email dài theo phong cách professional engineering.

### Advanced Vocabulary Bank - 50 Words / Phrases

| # | Word / Phrase | Vietnamese study note | Engineering example |
| --- | --- | --- | --- |
| 1 | `maintainable direction` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable direction` in a professional update. |
| 2 | `maintainable boundary` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable boundary` in a professional update. |
| 3 | `maintainable readiness` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable readiness` in a professional update. |
| 4 | `maintainable maturity` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable maturity` in a professional update. |
| 5 | `measurable alignment` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable alignment` in a professional update. |
| 6 | `measurable assumption` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable assumption` in a professional update. |
| 7 | `measurable constraint` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable constraint` in a professional update. |
| 8 | `measurable decision` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable decision` in a professional update. |
| 9 | `measurable evidence` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable evidence` in a professional update. |
| 10 | `measurable impact` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable impact` in a professional update. |
| 11 | `measurable priority` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable priority` in a professional update. |
| 12 | `measurable recommendation` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable recommendation` in a professional update. |
| 13 | `measurable trade-off` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable trade-off` in a professional update. |
| 14 | `measurable proposal` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable proposal` in a professional update. |
| 15 | `measurable risk` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable risk` in a professional update. |
| 16 | `measurable migration` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable migration` in a professional update. |
| 17 | `measurable rollout` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable rollout` in a professional update. |
| 18 | `measurable governance` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable governance` in a professional update. |
| 19 | `measurable ownership` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable ownership` in a professional update. |
| 20 | `measurable escalation` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable escalation` in a professional update. |
| 21 | `measurable dependency` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable dependency` in a professional update. |
| 22 | `measurable feasibility` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable feasibility` in a professional update. |
| 23 | `measurable complexity` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable complexity` in a professional update. |
| 24 | `measurable resilience` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable resilience` in a professional update. |
| 25 | `measurable communication` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable communication` in a professional update. |
| 26 | `measurable documentation` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable documentation` in a professional update. |
| 27 | `measurable analysis` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable analysis` in a professional update. |
| 28 | `measurable strategy` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable strategy` in a professional update. |
| 29 | `measurable planning` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable planning` in a professional update. |
| 30 | `measurable execution` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable execution` in a professional update. |
| 31 | `measurable context` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable context` in a professional update. |
| 32 | `measurable scope` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable scope` in a professional update. |
| 33 | `measurable quality` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable quality` in a professional update. |
| 34 | `measurable confidence` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable confidence` in a professional update. |
| 35 | `measurable narrative` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable narrative` in a professional update. |
| 36 | `measurable summary` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable summary` in a professional update. |
| 37 | `measurable register` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable register` in a professional update. |
| 38 | `measurable tone` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable tone` in a professional update. |
| 39 | `measurable reasoning` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable reasoning` in a professional update. |
| 40 | `measurable framing` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable framing` in a professional update. |
| 41 | `measurable direction` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable direction` in a professional update. |
| 42 | `measurable boundary` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable boundary` in a professional update. |
| 43 | `measurable readiness` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable readiness` in a professional update. |
| 44 | `measurable maturity` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `measurable maturity` in a professional update. |
| 45 | `actionable alignment` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable alignment` in a professional update. |
| 46 | `actionable assumption` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable assumption` in a professional update. |
| 47 | `actionable constraint` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable constraint` in a professional update. |
| 48 | `actionable decision` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable decision` in a professional update. |
| 49 | `actionable evidence` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable evidence` in a professional update. |
| 50 | `actionable impact` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable impact` in a professional update. |

### Technical Vocabulary Bank - 25 Terms

| # | Word / Phrase | Vietnamese study note | Engineering example |
| --- | --- | --- | --- |
| 1 | `frontend cluster` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend cluster` during implementation. |
| 2 | `frontend runtime` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend runtime` during implementation. |
| 3 | `frontend scanner` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend scanner` during implementation. |
| 4 | `frontend report` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend report` during implementation. |
| 5 | `frontend probe` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend probe` during implementation. |
| 6 | `frontend rule` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend rule` during implementation. |
| 7 | `frontend budget` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend budget` during implementation. |
| 8 | `backend contract` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend contract` during implementation. |
| 9 | `backend gateway` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend gateway` during implementation. |
| 10 | `backend pipeline` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend pipeline` during implementation. |
| 11 | `backend service` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend service` during implementation. |
| 12 | `backend module` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend module` during implementation. |
| 13 | `backend boundary` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend boundary` during implementation. |
| 14 | `backend policy` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend policy` during implementation. |
| 15 | `backend strategy` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend strategy` during implementation. |
| 16 | `backend metric` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend metric` during implementation. |
| 17 | `backend dashboard` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend dashboard` during implementation. |
| 18 | `backend runbook` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend runbook` during implementation. |
| 19 | `backend migration` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend migration` during implementation. |
| 20 | `backend adapter` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend adapter` during implementation. |
| 21 | `backend workflow` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend workflow` during implementation. |
| 22 | `backend constraint` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend constraint` during implementation. |
| 23 | `backend risk` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend risk` during implementation. |
| 24 | `backend monitor` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend monitor` during implementation. |
| 25 | `backend alert` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend alert` during implementation. |

### Advanced Grammar Focus

```text
1. Complex sentence:
   Although + contrast, main clause + reason/result.

2. Cause-effect chain:
   Because X happened, Y was affected, so we decided to Z.

3. Hedging for professional tone:
   It seems that ...
   This may indicate that ...
   We might want to consider ...

4. Long paragraph structure:
   Topic sentence -> context -> evidence -> analysis -> decision -> next step.
```

### Idioms / Professional Expressions

| Expression | Vietnamese note | Safe engineering sentence |
| --- | --- | --- |
| `back to square one` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | The first approach failed, so we are back to square one. |
| `ballpark estimate` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | Can you give me a ballpark estimate before planning? |
| `big picture` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | Before discussing details, let us look at the big picture. |
| `break it down` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | The task is large, so we should break it down. |
| `bring to the table` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | Each team brings useful context to the table. |
| `call it a day` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | The tests are green, so we can call it a day. |
| `circle back` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | Let us circle back after we check the logs. |
| `deep dive` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | We need a deep dive into the latency issue. |

### Long Paragraph Writing Template

```text
The current issue is related to ...
At first, the team assumed that ...
However, after checking ..., we found that ...
This matters because ...
Although one option is ..., it may increase ...
Therefore, I recommend ...
The next step is to ...
```

### Long Email Template

```text
Subject: Update on [project/issue/release]

Hi [Name/Team],

I want to share an update on [topic]. The current status is [status], and the main context is [context].

After reviewing [logs/code/requirements], we found that [finding]. This affects [users/system/team] because [impact].

There are two possible options. Option A is [option], which is useful because [benefit], but it may create [risk]. Option B is [option], which reduces [risk], but requires [cost/time/dependency].

My recommendation is [recommendation]. This seems like the best trade-off because [reason].

The next steps are:
1. [action + owner + time]
2. [action + owner + time]
3. [action + owner + time]

Please let me know if you see any risk or if you prefer a different direction.

Best regards,
[Your Name]
```

### Writing Task

Viết một email 180-250 từ về một tình huống kỹ thuật thật: bug production, thay đổi scope, proposal architecture, incident, hoặc release risk. Dùng ít nhất 12 từ advanced, 6 từ technical và 2 idioms/professional expressions trong chương.

<!-- ADVANCED_EXPANSION_END -->



