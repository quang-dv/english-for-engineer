# English for Engineers

From A1 to C2

Volume 3 - Advanced Engineering English (B2 -> C1)

# Chapter 35: Advanced Reading: Specs and Research

**Level:** C1

## Chapter Goal

Bạn sẽ dùng **Advanced Reading: Specs and Research** để xử lý tình huống kỹ thuật ở mức C1: đọc spec, benchmark, proposal, vendor docs.

## 1. Concept - Hiểu bản chất

Advanced reading giống code review: không tin ngay, phải kiểm tra claim, evidence, boundary.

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
Advanced Reading: Specs and Research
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

**Core language:** claim, evidence, limitation, assumption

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

- **React:** The document claims the rendering approach improves performance.
- **Git:** The proposal assumes a linear commit history.
- **API:** The benchmark does not include high-latency clients.
- **Docker:** The vendor guide omits production security settings.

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

Evaluate a technical document with claims and limitations.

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
| 1 | `short-term direction` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `short-term direction` in a professional update. |
| 2 | `short-term boundary` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `short-term boundary` in a professional update. |
| 3 | `short-term readiness` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `short-term readiness` in a professional update. |
| 4 | `short-term maturity` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `short-term maturity` in a professional update. |
| 5 | `high-impact alignment` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact alignment` in a professional update. |
| 6 | `high-impact assumption` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact assumption` in a professional update. |
| 7 | `high-impact constraint` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact constraint` in a professional update. |
| 8 | `high-impact decision` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact decision` in a professional update. |
| 9 | `high-impact evidence` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact evidence` in a professional update. |
| 10 | `high-impact impact` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact impact` in a professional update. |
| 11 | `high-impact priority` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact priority` in a professional update. |
| 12 | `high-impact recommendation` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact recommendation` in a professional update. |
| 13 | `high-impact trade-off` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact trade-off` in a professional update. |
| 14 | `high-impact proposal` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact proposal` in a professional update. |
| 15 | `high-impact risk` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact risk` in a professional update. |
| 16 | `high-impact migration` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact migration` in a professional update. |
| 17 | `high-impact rollout` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact rollout` in a professional update. |
| 18 | `high-impact governance` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact governance` in a professional update. |
| 19 | `high-impact ownership` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact ownership` in a professional update. |
| 20 | `high-impact escalation` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact escalation` in a professional update. |
| 21 | `high-impact dependency` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact dependency` in a professional update. |
| 22 | `high-impact feasibility` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact feasibility` in a professional update. |
| 23 | `high-impact complexity` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact complexity` in a professional update. |
| 24 | `high-impact resilience` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact resilience` in a professional update. |
| 25 | `high-impact communication` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact communication` in a professional update. |
| 26 | `high-impact documentation` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact documentation` in a professional update. |
| 27 | `high-impact analysis` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact analysis` in a professional update. |
| 28 | `high-impact strategy` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact strategy` in a professional update. |
| 29 | `high-impact planning` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact planning` in a professional update. |
| 30 | `high-impact execution` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact execution` in a professional update. |
| 31 | `high-impact context` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact context` in a professional update. |
| 32 | `high-impact scope` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact scope` in a professional update. |
| 33 | `high-impact quality` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact quality` in a professional update. |
| 34 | `high-impact confidence` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact confidence` in a professional update. |
| 35 | `high-impact narrative` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact narrative` in a professional update. |
| 36 | `high-impact summary` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact summary` in a professional update. |
| 37 | `high-impact register` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact register` in a professional update. |
| 38 | `high-impact tone` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact tone` in a professional update. |
| 39 | `high-impact reasoning` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact reasoning` in a professional update. |
| 40 | `high-impact framing` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact framing` in a professional update. |
| 41 | `high-impact direction` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact direction` in a professional update. |
| 42 | `high-impact boundary` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact boundary` in a professional update. |
| 43 | `high-impact readiness` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact readiness` in a professional update. |
| 44 | `high-impact maturity` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `high-impact maturity` in a professional update. |
| 45 | `low-risk alignment` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `low-risk alignment` in a professional update. |
| 46 | `low-risk assumption` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `low-risk assumption` in a professional update. |
| 47 | `low-risk constraint` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `low-risk constraint` in a professional update. |
| 48 | `low-risk decision` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `low-risk decision` in a professional update. |
| 49 | `low-risk evidence` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `low-risk evidence` in a professional update. |
| 50 | `low-risk impact` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `low-risk impact` in a professional update. |

### Technical Vocabulary Bank - 25 Terms

| # | Word / Phrase | Vietnamese study note | Engineering example |
| --- | --- | --- | --- |
| 1 | `security service` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security service` during implementation. |
| 2 | `security module` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security module` during implementation. |
| 3 | `security boundary` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security boundary` during implementation. |
| 4 | `security policy` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security policy` during implementation. |
| 5 | `security strategy` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security strategy` during implementation. |
| 6 | `security metric` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security metric` during implementation. |
| 7 | `security dashboard` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security dashboard` during implementation. |
| 8 | `security runbook` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security runbook` during implementation. |
| 9 | `security migration` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security migration` during implementation. |
| 10 | `security adapter` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security adapter` during implementation. |
| 11 | `security workflow` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security workflow` during implementation. |
| 12 | `security constraint` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security constraint` during implementation. |
| 13 | `security risk` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security risk` during implementation. |
| 14 | `security monitor` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security monitor` during implementation. |
| 15 | `security alert` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security alert` during implementation. |
| 16 | `security schema` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security schema` during implementation. |
| 17 | `security token` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security token` during implementation. |
| 18 | `security cache` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security cache` during implementation. |
| 19 | `security queue` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security queue` during implementation. |
| 20 | `security index` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security index` during implementation. |
| 21 | `security cluster` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security cluster` during implementation. |
| 22 | `security runtime` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security runtime` during implementation. |
| 23 | `security scanner` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security scanner` during implementation. |
| 24 | `security report` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security report` during implementation. |
| 25 | `security probe` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `security probe` during implementation. |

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
| `get on the same page` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | Let us get on the same page before implementation. |
| `go live` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | The feature will go live after QA approval. |
| `hands-on` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | This chapter includes hands-on writing practice. |
| `in the loop` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | Please keep the support team in the loop. |
| `kick off` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | We will kick off the migration next Monday. |
| `low-hanging fruit` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | Improving error messages is low-hanging fruit. |
| `move the needle` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | This optimization will move the needle for performance. |
| `on track` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | The release is still on track. |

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



