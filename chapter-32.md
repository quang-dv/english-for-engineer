# English for Engineers

From A1 to C2

Volume 3 - Advanced Engineering English (B2 -> C1)

# Chapter 32: Architecture Discussion

**Level:** B2

## Chapter Goal

Bạn sẽ dùng **Architecture Discussion** để xử lý tình huống kỹ thuật ở mức B2: mô tả architecture, dependency, data flow.

## 1. Concept - Hiểu bản chất

Architecture English giống system diagram bằng chữ: component, relation, data flow, constraint.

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
Architecture Discussion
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

**Core language:** noun phrases, linking phrases, technical connectors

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

- **React:** The frontend sends user actions to the API layer.
- **Git:** The monorepo contains shared packages and app modules.
- **API:** The gateway routes requests to internal services.
- **Docker:** Each service runs in an isolated container.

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

Explain an architecture diagram in 2 paragraphs.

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
| 1 | `actionable priority` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable priority` in a professional update. |
| 2 | `actionable recommendation` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable recommendation` in a professional update. |
| 3 | `actionable trade-off` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable trade-off` in a professional update. |
| 4 | `actionable proposal` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable proposal` in a professional update. |
| 5 | `actionable risk` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable risk` in a professional update. |
| 6 | `actionable migration` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable migration` in a professional update. |
| 7 | `actionable rollout` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable rollout` in a professional update. |
| 8 | `actionable governance` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable governance` in a professional update. |
| 9 | `actionable ownership` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable ownership` in a professional update. |
| 10 | `actionable escalation` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable escalation` in a professional update. |
| 11 | `actionable dependency` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable dependency` in a professional update. |
| 12 | `actionable feasibility` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable feasibility` in a professional update. |
| 13 | `actionable complexity` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable complexity` in a professional update. |
| 14 | `actionable resilience` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable resilience` in a professional update. |
| 15 | `actionable communication` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable communication` in a professional update. |
| 16 | `actionable documentation` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable documentation` in a professional update. |
| 17 | `actionable analysis` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable analysis` in a professional update. |
| 18 | `actionable strategy` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable strategy` in a professional update. |
| 19 | `actionable planning` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable planning` in a professional update. |
| 20 | `actionable execution` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable execution` in a professional update. |
| 21 | `actionable context` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable context` in a professional update. |
| 22 | `actionable scope` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable scope` in a professional update. |
| 23 | `actionable quality` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable quality` in a professional update. |
| 24 | `actionable confidence` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable confidence` in a professional update. |
| 25 | `actionable narrative` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable narrative` in a professional update. |
| 26 | `actionable summary` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable summary` in a professional update. |
| 27 | `actionable register` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable register` in a professional update. |
| 28 | `actionable tone` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable tone` in a professional update. |
| 29 | `actionable reasoning` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable reasoning` in a professional update. |
| 30 | `actionable framing` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable framing` in a professional update. |
| 31 | `actionable direction` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable direction` in a professional update. |
| 32 | `actionable boundary` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable boundary` in a professional update. |
| 33 | `actionable readiness` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable readiness` in a professional update. |
| 34 | `actionable maturity` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `actionable maturity` in a professional update. |
| 35 | `defensible alignment` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible alignment` in a professional update. |
| 36 | `defensible assumption` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible assumption` in a professional update. |
| 37 | `defensible constraint` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible constraint` in a professional update. |
| 38 | `defensible decision` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible decision` in a professional update. |
| 39 | `defensible evidence` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible evidence` in a professional update. |
| 40 | `defensible impact` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible impact` in a professional update. |
| 41 | `defensible priority` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible priority` in a professional update. |
| 42 | `defensible recommendation` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible recommendation` in a professional update. |
| 43 | `defensible trade-off` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible trade-off` in a professional update. |
| 44 | `defensible proposal` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible proposal` in a professional update. |
| 45 | `defensible risk` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible risk` in a professional update. |
| 46 | `defensible migration` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible migration` in a professional update. |
| 47 | `defensible rollout` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible rollout` in a professional update. |
| 48 | `defensible governance` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible governance` in a professional update. |
| 49 | `defensible ownership` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible ownership` in a professional update. |
| 50 | `defensible escalation` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible escalation` in a professional update. |

### Technical Vocabulary Bank - 25 Terms

| # | Word / Phrase | Vietnamese study note | Engineering example |
| --- | --- | --- | --- |
| 1 | `backend schema` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend schema` during implementation. |
| 2 | `backend token` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend token` during implementation. |
| 3 | `backend cache` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend cache` during implementation. |
| 4 | `backend queue` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend queue` during implementation. |
| 5 | `backend index` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend index` during implementation. |
| 6 | `backend cluster` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend cluster` during implementation. |
| 7 | `backend runtime` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend runtime` during implementation. |
| 8 | `backend scanner` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend scanner` during implementation. |
| 9 | `backend report` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend report` during implementation. |
| 10 | `backend probe` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend probe` during implementation. |
| 11 | `backend rule` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend rule` during implementation. |
| 12 | `backend budget` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `backend budget` during implementation. |
| 13 | `docker contract` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker contract` during implementation. |
| 14 | `docker gateway` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker gateway` during implementation. |
| 15 | `docker pipeline` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker pipeline` during implementation. |
| 16 | `docker service` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker service` during implementation. |
| 17 | `docker module` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker module` during implementation. |
| 18 | `docker boundary` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker boundary` during implementation. |
| 19 | `docker policy` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker policy` during implementation. |
| 20 | `docker strategy` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker strategy` during implementation. |
| 21 | `docker metric` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker metric` during implementation. |
| 22 | `docker dashboard` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker dashboard` during implementation. |
| 23 | `docker runbook` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker runbook` during implementation. |
| 24 | `docker migration` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker migration` during implementation. |
| 25 | `docker adapter` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker adapter` during implementation. |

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
| `break it down` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | The task is large, so we should break it down. |
| `bring to the table` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | Each team brings useful context to the table. |
| `call it a day` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | The tests are green, so we can call it a day. |
| `circle back` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | Let us circle back after we check the logs. |
| `deep dive` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | We need a deep dive into the latency issue. |
| `drop the ball` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | We dropped the ball by missing the release note. |
| `edge case` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | This is an edge case, but it can affect real users. |
| `follow up` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | I will follow up with the backend team. |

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



