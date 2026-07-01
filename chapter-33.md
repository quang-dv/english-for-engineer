# English for Engineers

From A1 to C2

Volume 3 - Advanced Engineering English (B2 -> C1)

# Chapter 33: RFCs and Design Proposals

**Level:** C1

## Chapter Goal

Bạn sẽ dùng **RFCs and Design Proposals** để xử lý tình huống kỹ thuật ở mức C1: viết proposal, motivation, non-goals, trade-offs.

## 1. Concept - Hiểu bản chất

RFC giống pull request cho decision: không chỉ đề xuất code, mà đề xuất hướng đi.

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
RFCs and Design Proposals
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

**Core language:** formal register, precise claims, scoped language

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

- **React:** This proposal introduces a shared component API.
- **Git:** The migration will be rolled out branch by branch.
- **API:** The design adds idempotency keys to write endpoints.
- **Docker:** The proposal standardizes base images across services.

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

Draft an RFC outline for a technical change.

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
| 1 | `defensible dependency` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible dependency` in a professional update. |
| 2 | `defensible feasibility` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible feasibility` in a professional update. |
| 3 | `defensible complexity` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible complexity` in a professional update. |
| 4 | `defensible resilience` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible resilience` in a professional update. |
| 5 | `defensible communication` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible communication` in a professional update. |
| 6 | `defensible documentation` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible documentation` in a professional update. |
| 7 | `defensible analysis` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible analysis` in a professional update. |
| 8 | `defensible strategy` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible strategy` in a professional update. |
| 9 | `defensible planning` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible planning` in a professional update. |
| 10 | `defensible execution` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible execution` in a professional update. |
| 11 | `defensible context` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible context` in a professional update. |
| 12 | `defensible scope` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible scope` in a professional update. |
| 13 | `defensible quality` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible quality` in a professional update. |
| 14 | `defensible confidence` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible confidence` in a professional update. |
| 15 | `defensible narrative` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible narrative` in a professional update. |
| 16 | `defensible summary` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible summary` in a professional update. |
| 17 | `defensible register` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible register` in a professional update. |
| 18 | `defensible tone` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible tone` in a professional update. |
| 19 | `defensible reasoning` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible reasoning` in a professional update. |
| 20 | `defensible framing` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible framing` in a professional update. |
| 21 | `defensible direction` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible direction` in a professional update. |
| 22 | `defensible boundary` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible boundary` in a professional update. |
| 23 | `defensible readiness` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible readiness` in a professional update. |
| 24 | `defensible maturity` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `defensible maturity` in a professional update. |
| 25 | `long-term alignment` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term alignment` in a professional update. |
| 26 | `long-term assumption` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term assumption` in a professional update. |
| 27 | `long-term constraint` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term constraint` in a professional update. |
| 28 | `long-term decision` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term decision` in a professional update. |
| 29 | `long-term evidence` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term evidence` in a professional update. |
| 30 | `long-term impact` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term impact` in a professional update. |
| 31 | `long-term priority` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term priority` in a professional update. |
| 32 | `long-term recommendation` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term recommendation` in a professional update. |
| 33 | `long-term trade-off` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term trade-off` in a professional update. |
| 34 | `long-term proposal` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term proposal` in a professional update. |
| 35 | `long-term risk` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term risk` in a professional update. |
| 36 | `long-term migration` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term migration` in a professional update. |
| 37 | `long-term rollout` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term rollout` in a professional update. |
| 38 | `long-term governance` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term governance` in a professional update. |
| 39 | `long-term ownership` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term ownership` in a professional update. |
| 40 | `long-term escalation` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term escalation` in a professional update. |
| 41 | `long-term dependency` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term dependency` in a professional update. |
| 42 | `long-term feasibility` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term feasibility` in a professional update. |
| 43 | `long-term complexity` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term complexity` in a professional update. |
| 44 | `long-term resilience` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term resilience` in a professional update. |
| 45 | `long-term communication` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term communication` in a professional update. |
| 46 | `long-term documentation` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term documentation` in a professional update. |
| 47 | `long-term analysis` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term analysis` in a professional update. |
| 48 | `long-term strategy` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term strategy` in a professional update. |
| 49 | `long-term planning` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term planning` in a professional update. |
| 50 | `long-term execution` | từ/cụm nâng cao; dùng cho phân tích, lập luận, tài liệu dài | This helps explain `long-term execution` in a professional update. |

### Technical Vocabulary Bank - 25 Terms

| # | Word / Phrase | Vietnamese study note | Engineering example |
| --- | --- | --- | --- |
| 1 | `docker workflow` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker workflow` during implementation. |
| 2 | `docker constraint` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker constraint` during implementation. |
| 3 | `docker risk` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker risk` during implementation. |
| 4 | `docker monitor` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker monitor` during implementation. |
| 5 | `docker alert` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker alert` during implementation. |
| 6 | `docker schema` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker schema` during implementation. |
| 7 | `docker token` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker token` during implementation. |
| 8 | `docker cache` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker cache` during implementation. |
| 9 | `docker queue` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker queue` during implementation. |
| 10 | `docker index` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker index` during implementation. |
| 11 | `docker cluster` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker cluster` during implementation. |
| 12 | `docker runtime` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker runtime` during implementation. |
| 13 | `docker scanner` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker scanner` during implementation. |
| 14 | `docker report` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker report` during implementation. |
| 15 | `docker probe` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker probe` during implementation. |
| 16 | `docker rule` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker rule` during implementation. |
| 17 | `docker budget` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `docker budget` during implementation. |
| 18 | `cloud contract` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `cloud contract` during implementation. |
| 19 | `cloud gateway` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `cloud gateway` during implementation. |
| 20 | `cloud pipeline` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `cloud pipeline` during implementation. |
| 21 | `cloud service` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `cloud service` during implementation. |
| 22 | `cloud module` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `cloud module` during implementation. |
| 23 | `cloud boundary` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `cloud boundary` during implementation. |
| 24 | `cloud policy` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `cloud policy` during implementation. |
| 25 | `cloud strategy` | từ chuyên ngành IT; học theo workflow và ví dụ thực tế | The team discussed `cloud strategy` during implementation. |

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
| `circle back` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | Let us circle back after we check the logs. |
| `deep dive` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | We need a deep dive into the latency issue. |
| `drop the ball` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | We dropped the ball by missing the release note. |
| `edge case` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | This is an edge case, but it can affect real users. |
| `follow up` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | I will follow up with the backend team. |
| `get buy-in` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | We need to get buy-in before changing the API contract. |
| `get on the same page` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | Let us get on the same page before implementation. |
| `go live` | cụm diễn đạt professional; ưu tiên dùng trong meeting/chat, hạn chế trong RFC formal | The feature will go live after QA approval. |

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



