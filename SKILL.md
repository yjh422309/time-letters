---
name: time-letters
description: 时光来信（Time Letters）是为绿联 AI NAS 家庭用户打造的照片记忆管家：每周自动扫描相册中新增的家庭照片，按 EXIF 拍摄时间与地点聚类成记忆事件，生成本周家庭记忆卡并保存到知识库；每月整理历年那年今日的照片，生成回忆合集。全程以只读操作为主，新建相册等会修改状态的操作必须先经用户确认，照片数据只在本地 NAS 内处理，不发送到任何外部服务。适用于想定期回顾家庭照片、又不想花时间手动整理相册的用户。当用户提出整理本周照片、生成照片周报、看看那年今日、把旅行照片建成相册等需求时使用。
---

# Goal

时光来信帮助家庭用户把绿联 AI NAS 相册里不断新增的照片，自动整理成可以回顾的家庭记忆：

- 每周扫描最近 7 天新增的照片，按 EXIF 拍摄时间与地点聚类成若干个记忆事件，为每个事件拟一条简短标题，汇总成一张本周家庭记忆卡。
- 每月运行一次那年今日流程，把历年与今天同月同日的照片按年份分组，汇总成一份回忆合集卡。
- 记忆卡草稿先呈给用户查看，经用户确认后保存到知识库的家庭记忆专区；事件相册只在用户逐项确认后才创建。
- 全流程以只读操作为主：不移动、不重命名、不删除任何原始照片；所有照片数据只在本地 NAS 内处理。

每次运行的最终交付物是：一份记忆事件清单、一张已保存到知识库的记忆卡，以及经用户确认后创建的事件相册（可选）。

# Required input

- 触发方式：定时触发（默认每周日 20:00 运行每周流程，每月 1 日 09:00 运行那年今日流程），或用户随时用自然语言提出，例如“整理一下这周的照片”“看看那年今日”“把上周去海边的照片整理一下”。
- 照片范围：默认家庭共享相册的全部照片；用户可以指定某个相册作为本次整理的范围。
- 时间范围：每周流程默认最近 7 天；那年今日流程默认历年与今天同月同日的照片。用户可以临时指定其他时间段。
- 记忆卡保存位置：默认知识库中的家庭记忆专区；用户可以指定知识库中的其他位置。
- 用户确认：创建相册属于会修改状态的操作，执行前必须向用户展示拟创建的相册清单（相册名称、每个相册包含的照片数量与代表照片），取得明确确认后才执行。用户可以修改事件标题、剔除某个事件，或选择只保存记忆卡、不创建相册。具体的确认方式与安全边界见 [审批与安全说明](references/approval-and-safety.md)。

# Generation-time capability evidence

- `ug-photo` → `photo-agent`
- `ug-knowledge` → `knowledge-agent`

# Workflow

本技能包含两个流程：每周记忆整理与那年今日回忆合集。每周流程的聚类规则与记忆卡模板见 [每周记忆流程详解](references/weekly-memory-flow.md)，那年今日的分组规则与合集卡模板见 [那年今日流程详解](references/on-this-day-flow.md)。

## 流程一：每周记忆整理

步骤 1（只读）：扫描最近 7 天的照片并按时间与地点分组。

delegate --target photo-agent --instruction 'Use ug-photo search-picture to list the photos in the family shared album whose EXIF capture dates fall within the last 7 days. Group the photos by capture date, and by EXIF location when location data is present. This step only reads data and changes nothing. Report the photo count and the capture date range for each group.'

步骤 2（只读）：为每个照片分组标注场景。

delegate --target photo-agent --instruction 'Use ug-photo search-classify to assign one simple scene label to each photo group from the previous step, such as family gathering, travel, food, nature, pets, or daily life. This step only reads data. Report the label chosen for each group.'

步骤 3（只读，可选）：为每个分组挑选代表照片。

delegate --target photo-agent --instruction 'Use ug-photo vision-vlm to choose up to three representative photos for each photo group, preferring clear faces, sharp focus, and varied composition. This step only reads data. Report the chosen photo identifiers for each group.'

步骤 4：根据分组结果生成本周记忆卡草稿。草稿包含：本周照片总数、每个记忆事件的日期、地点（如有）、场景标签、拟定的事件标题、照片数量与代表照片。把草稿完整呈给用户，进入等待确认状态；用户可以修改事件标题、剔除事件，或要求只保存记忆卡而不创建相册。

步骤 5（会修改状态，仅在用户确认后执行）：为确认保留的每个记忆事件创建一个相册，并把该事件的照片加入相册。

delegate --target photo-agent --instruction 'Use ug-photo create-album to create one album for each memory event approved by the user in the confirmed draft. Name each album with the event date and the approved event title, and add the photos of that event group to the album. Never move, rename, or delete any original photo.'

步骤 6（会修改状态，仅在用户确认后执行）：把最终版记忆卡文本保存到知识库的家庭记忆专区。

delegate --target knowledge-agent --instruction 'Use ug-knowledge save-text to save the approved weekly memory card text into the family memory collection of the knowledge base. Title the saved text with the week range and the words Weekly Memory Card.'

## 流程二：那年今日回忆合集

步骤 1（只读）：扫描历年与今天同月同日的照片并按年份分组。

delegate --target photo-agent --instruction 'Use ug-photo search-picture to list the photos in the family shared album whose EXIF capture month and day match today, across all previous years. Group the photos by capture year. This step only reads data and changes nothing. Report the photo count for each year.'

步骤 2：生成回忆合集草稿。草稿按年份排列，每一年包含照片数量与代表照片，并为整个合集拟一条标题。把草稿呈给用户，进入等待确认状态。

步骤 3（会修改状态，仅在用户确认后执行）：创建一个那年今日合集相册，加入用户确认保留的全部照片。

delegate --target photo-agent --instruction 'Use ug-photo create-album to create one album for the approved On This Day collection. Name the album with the date of today and the words On This Day, and add the approved photos from every year group. Never move, rename, or delete any original photo.'

步骤 4（会修改状态，仅在用户确认后执行）：把合集卡文本保存到知识库的家庭记忆专区。

delegate --target knowledge-agent --instruction 'Use ug-knowledge save-text to save the approved On This Day collection card text into the family memory collection of the knowledge base. Title the saved text with the date of today and the words On This Day.'

# Completion and failure

- completed：记忆卡已保存到知识库；如用户确认了创建相册，对应相册已创建完成。结束时向用户汇报：本次整理的事件数量、照片总数、记忆卡的保存位置，以及新建相册的清单。
- waiting_user：记忆卡草稿已生成并呈给用户，等待用户查看、修改标题或选择要保留的事件。在得到回复之前不执行任何后续步骤；本次会话结束时仍未得到回复的，保留草稿内容并结束，不执行任何会修改状态的操作。
- waiting_approval：拟创建的相册清单已呈给用户，等待明确确认。未得到确认前，不调用任何会修改状态的操作。
- cancelled：用户取消本次整理时，立即停止后续步骤；已经完成的只读扫描结果直接丢弃，不保存记忆卡，也不创建相册。
- failed：某个委托步骤失败时，向用户说明失败发生在哪一步、已经完成到哪一步；重试时只从失败步骤重新开始，不重复执行已经确认并完成的写操作。
- 空结果处理：如果某个扫描步骤返回 no results（没有符合条件的照片），如实告诉用户本周没有新增照片，或历年那年今日没有照片，结束对应流程；不生成空的记忆卡，也不创建空相册。
- 信息不完整处理：照片缺少 EXIF 拍摄时间时，按相册时间线给出的日期归入对应日期分组，并在记忆卡中注明该事件的时间来源不完整；照片缺少地点信息时只按日期分组，不猜测缺失的地点。
