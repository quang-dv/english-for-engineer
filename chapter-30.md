# English for Engineers

From A1 to C2

Volume 2 - Professional Communication (B1 -> B2)

# Chapter 30: Code Review Language

**Level:** B2

## Chapter Goal

Bạn sẽ dùng **Code Review Language** để xử lý tình huống kỹ thuật ở mức B2: review lịch sự, rõ, có actionable feedback.

## 1. Concept - Hiểu bản chất

Review comment giống lint rule có empathy: chỉ ra issue, lý do, và hướng sửa.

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
Code Review Language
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

**Core language:** hedging, suggestions, reasons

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

- **React:** Consider extracting this into a reusable hook.
- **Git:** Could we squash these commits before merging?
- **API:** This validation might reject valid payloads.
- **Docker:** We may want to pin the image version.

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

Write 10 polite code review comments.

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
| 1 | `reliable context` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `reliable context` in a professional update. |
| 2 | `reliable scope` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `reliable scope` in a professional update. |
| 3 | `reliable quality` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `reliable quality` in a professional update. |
| 4 | `reliable confidence` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `reliable confidence` in a professional update. |
| 5 | `reliable narrative` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `reliable narrative` in a professional update. |
| 6 | `reliable summary` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `reliable summary` in a professional update. |
| 7 | `reliable register` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `reliable register` in a professional update. |
| 8 | `reliable tone` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `reliable tone` in a professional update. |
| 9 | `reliable reasoning` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `reliable reasoning` in a professional update. |
| 10 | `reliable framing` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `reliable framing` in a professional update. |
| 11 | `reliable direction` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `reliable direction` in a professional update. |
| 12 | `reliable boundary` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `reliable boundary` in a professional update. |
| 13 | `reliable readiness` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `reliable readiness` in a professional update. |
| 14 | `reliable maturity` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `reliable maturity` in a professional update. |
| 15 | `maintainable alignment` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable alignment` in a professional update. |
| 16 | `maintainable assumption` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable assumption` in a professional update. |
| 17 | `maintainable constraint` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable constraint` in a professional update. |
| 18 | `maintainable decision` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable decision` in a professional update. |
| 19 | `maintainable evidence` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable evidence` in a professional update. |
| 20 | `maintainable impact` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable impact` in a professional update. |
| 21 | `maintainable priority` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable priority` in a professional update. |
| 22 | `maintainable recommendation` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable recommendation` in a professional update. |
| 23 | `maintainable trade-off` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable trade-off` in a professional update. |
| 24 | `maintainable proposal` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable proposal` in a professional update. |
| 25 | `maintainable risk` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable risk` in a professional update. |
| 26 | `maintainable migration` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable migration` in a professional update. |
| 27 | `maintainable rollout` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable rollout` in a professional update. |
| 28 | `maintainable governance` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable governance` in a professional update. |
| 29 | `maintainable ownership` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable ownership` in a professional update. |
| 30 | `maintainable escalation` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable escalation` in a professional update. |
| 31 | `maintainable dependency` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable dependency` in a professional update. |
| 32 | `maintainable feasibility` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable feasibility` in a professional update. |
| 33 | `maintainable complexity` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable complexity` in a professional update. |
| 34 | `maintainable resilience` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable resilience` in a professional update. |
| 35 | `maintainable communication` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable communication` in a professional update. |
| 36 | `maintainable documentation` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable documentation` in a professional update. |
| 37 | `maintainable analysis` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable analysis` in a professional update. |
| 38 | `maintainable strategy` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable strategy` in a professional update. |
| 39 | `maintainable planning` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable planning` in a professional update. |
| 40 | `maintainable execution` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable execution` in a professional update. |
| 41 | `maintainable context` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable context` in a professional update. |
| 42 | `maintainable scope` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable scope` in a professional update. |
| 43 | `maintainable quality` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable quality` in a professional update. |
| 44 | `maintainable confidence` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable confidence` in a professional update. |
| 45 | `maintainable narrative` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable narrative` in a professional update. |
| 46 | `maintainable summary` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable summary` in a professional update. |
| 47 | `maintainable register` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable register` in a professional update. |
| 48 | `maintainable tone` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable tone` in a professional update. |
| 49 | `maintainable reasoning` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable reasoning` in a professional update. |
| 50 | `maintainable framing` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `maintainable framing` in a professional update. |

### Technical Vocabulary Bank - 25 Terms

| # | Word / Phrase | Vietnamese study note | Engineering example |
| --- | --- | --- | --- |
| 1 | `api rule` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `api rule` during implementation. |
| 2 | `api budget` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `api budget` during implementation. |
| 3 | `frontend contract` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend contract` during implementation. |
| 4 | `frontend gateway` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend gateway` during implementation. |
| 5 | `frontend pipeline` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend pipeline` during implementation. |
| 6 | `frontend service` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend service` during implementation. |
| 7 | `frontend module` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend module` during implementation. |
| 8 | `frontend boundary` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend boundary` during implementation. |
| 9 | `frontend policy` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend policy` during implementation. |
| 10 | `frontend strategy` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend strategy` during implementation. |
| 11 | `frontend metric` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend metric` during implementation. |
| 12 | `frontend dashboard` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend dashboard` during implementation. |
| 13 | `frontend runbook` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend runbook` during implementation. |
| 14 | `frontend migration` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend migration` during implementation. |
| 15 | `frontend adapter` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend adapter` during implementation. |
| 16 | `frontend workflow` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend workflow` during implementation. |
| 17 | `frontend constraint` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend constraint` during implementation. |
| 18 | `frontend risk` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend risk` during implementation. |
| 19 | `frontend monitor` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend monitor` during implementation. |
| 20 | `frontend alert` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend alert` during implementation. |
| 21 | `frontend schema` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend schema` during implementation. |
| 22 | `frontend token` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend token` during implementation. |
| 23 | `frontend cache` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend cache` during implementation. |
| 24 | `frontend queue` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend queue` during implementation. |
| 25 | `frontend index` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `frontend index` during implementation. |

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
| `touch base` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | Let us touch base after stand-up. |
| `under the hood` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | Under the hood, the hook uses local state. |
| `up and running` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | The local environment is up and running. |
| `back to square one` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | The first approach failed, so we are back to square one. |
| `ballpark estimate` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | Can you give me a ballpark estimate before planning? |
| `big picture` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | Before discussing details, let us look at the big picture. |
| `break it down` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | The task is large, so we should break it down. |
| `bring to the table` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | Each team brings useful context to the table. |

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



