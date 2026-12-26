# Human Accountable AI (HAA) v0.2 — Architecture refinement

Saddam Sayyaleh | 26 December 2026

## Architecture and research status

Human Accountable AI is a practitioner-developed architecture informed by my work in community participation, international development and humanitarian operations.

The original architecture brief, published in December 2026, illustrates how seven AI roles can support human review through HARNESS, GRAPH and LOOP. Human authorisation remains a requirement of the design.

Version 0.2 preserves HARNESS, GRAPH and LOOP while extending their operational meaning: how authority, evidence, responsibilities and obligations to people are preserved when plans and decisions change.

HAA remains an exploratory architecture. Its examples illustrate proposed mechanisms. Its effectiveness and comparative advantages have not been established. The proposed 21-day readiness review is not a certification.

## Field origins

The architecture begins with a question from my work in community participation: how do we carry people's concerns from what people tell us to the decisions that follow? In I Learn's youth research, young people in Ma’an raised separate concerns about school buildings and their treatment in school. The repairs-only plan in the original architecture brief is imagined. During the Gaza response, the work of procuring and adapting shelter arrangements raised a related question about delivery. At the time of the interview broadcast on 1 December 2023, the tents had not crossed; I cannot confirm whether they were ultimately delivered. These examples motivate the design, not evidence that HAA was used in those programmes.

Original documented examples: https://github.com/saddamsayyaleh/human-accountable-ai/tree/257bf397bc80012b9f569dc05804923e25505c1b ; Interview broadcast on 1 December 2023: https://www.thisamericanlife.org/817/transcript .

## Operational meaning of the architecture

HARNESS — authority and guardrails. Establish the human authority for a decision, permitted evidence, what must remain private, spending and scope limits, and when permission expires. If a material fact changes, recheck authority before relying on the previous approval. Human authorisation is required; implementation-specific enforcement must be checked. Keep protected information within authorised specialist processes.

GRAPH — relationships and responsibility. Trace a concern to its evidence, assumptions, decision and affected actions or obligations, with a responsible human owner and fallback. Sending a file does not mean responsibility has been accepted. A transfer needs explicit authorised acceptance, and an upstream change should flag affected downstream decisions and still-live duties until rechecked. A missing dependency is not evidence that an item is unaffected.

LOOP — verification and revision. Verify meaning, disposition, delivery, and outcome or unmet need separately. A notice or an administrative closure does not itself demonstrate a fulfilled obligation. Preserve a safe way to contest or reopen a decision when new testimony, failed delivery or changed assumptions emerge. Do not treat silence on a shared device as consent or force unsafe contact.

The original seven roles — Lipa, MENA, Mira, WebWeb, Hunter, Saddam Junior and Astra — represent one configuration of coordination, source review, bilingual meaning, accessibility, partnership and funding checks, and testing, with human responsibility for authorisation. The architecture can be organised around these functions without prescribing a particular number of agents. It should fit existing effective human workflows; remove added procedures that delay protection, disclose protected information or shift avoidable costs to people.

## Relationship to established work

This is a practitioner-developed synthesis, not a claim to have invented commitments, handover, dependency tracing or obligation identification. Relevant established work includes the following humanitarian, systems and AI comparators; none constitutes endorsement or validation of HAA:

• Munindar P. Singh (1999), An ontology for commitments in multiagent systems: https://www.csc2.ncsu.edu/faculty/mpsingh/papers/mas/ai%2Blaw-final.pdf

• NASA, Systems Engineering Handbook, §6.2 Requirements Management: https://www.nasa.gov/reference/6-2-requirements-management/

• AHRQ TeamSTEPPS, I-PASS structured handoff: https://www.ahrq.gov/teamstepps-program/curriculum/communication/tools/ipass.html

• Feng et al. (2026), Safe Actions Alone Do Not Ensure Safe Agents: Identifying Unfulfilled Obligations with Guard Models (ObligationBench): https://arxiv.org/html/2610.11773v4

• Liu & Liu (2026), Recoverability-Centered Trajectory Governance for Long-Horizon Clinical AI Agents: https://www.jmir.org/2026/1/e110563

• Core Humanitarian Standard (CHS), 2024, commitments 5–7: safe feedback and complaints, coordinated support and adaptation based on feedback and learning. https://handbook.corehumanitarianstandard.org/en/chs/2024/

• Alliance for Child Protection in Humanitarian Action (2024), Inter-Agency Guidelines for Case Management and Child Protection, 2nd edition: specialist guidance on follow-up, case-plan review, transfer, closure and reopening. https://alliancecpha.org/en/technical-materials/inter-agency-guidelines-case-management-and-child-protection

The open research question is whether explicit continuity checks preserve still-live obligations after changes to an authorised plan more effectively than strong existing practice, without unnecessary burden or retaining duties that have legitimately ended. This note proposes the architecture; it does not report an empirical comparison.

## Version history and citation

The original English and Arabic briefs remain available unchanged at https://github.com/saddamsayyaleh/human-accountable-ai/tree/257bf397bc80012b9f569dc05804923e25505c1b . Cite the original architecture as Saddam Sayyaleh, Human Accountable AI: Architecture Brief, December 2026 (that snapshot). Cite this refinement separately as Saddam Sayyaleh, Human Accountable AI (HAA) v0.2 — Architecture refinement, 26 December 2026, using this specific file's immutable published commit link. No DOI is assigned here.

## الذكاء الاصطناعي الخاضع للمساءلة البشرية (HAA) — تطوير البنية، الإصدار 0.2

صدام سياله | 26 كانون الأول 2026

### البنية وحالة البحث

طوّرتُ هذه البنية انطلاقًا من تجربتي العملية في المشاركة المجتمعية والتنمية الدولية والعمل الإنساني.

يوضّح الموجز الأصلي، المنشور في كانون الأول 2026، كيف يمكن لسبعة أدوار للذكاء الاصطناعي أن تدعم المراجعة البشرية من خلال HARNESS وGRAPH وLOOP، مع بقاء الموافقة البشرية شرطًا أساسيًا في طريقة العمل.

يحافظ الإصدار 0.2 على HARNESS وGRAPH وLOOP، ويوسّع معناها العملي: كيف نحافظ على الصلاحيات والأدلة والمسؤوليات والالتزامات تجاه الناس حين تتغيّر الخطط والقرارات؟

ما زالت HAA بنية استكشافية. وتوضّح أمثلتها آليات مقترحة للعمل، ولم تثبت بعد فعاليتها أو مزاياها مقارنة بالبدائل. كما أن مراجعة الجاهزية المقترحة على مدى 21 يومًا لا تمنح شهادة اعتماد.

### من تجربتي الميدانية

بدأ هذا العمل بسؤال رافقني في المشاركة المجتمعية: كيف نحافظ على ما قاله الناس منذ أن نستمع إليهم وحتى القرارات التي تُبنى على ما قالوه؟ في دراسة شبابية لـ«أنا أتعلّم»، طرح شباب معان مسألتين تتعلّقان بحال المدارس ومعاملة بعض المعلّمين للطلبة. أما الخطّة التي تقتصر على الصيانة في الموجز الأصلي فمثال افتراضي. وفي الاستجابة لغزّة، أعادت ترتيبات توريد المأوى إلى الواجهة سؤال إيصال المساعدة إلى الأسر. وقت المقابلة التي بُثّت في 1 كانون الأول 2023، لم تكن الخيام قد عبرت، ولا أستطيع تأكيد ما إذا كانت قد وصلت إلى الأسر في نهاية المطاف. هذه أمثلة دفعتني إلى تطوير الفكرة، وليست دليلًا على تطبيق HAA في تلك البرامج.

### المعنى العملي للبنية

HARNESS — الصلاحيات والحدود. نحدّد مَن يملك القرار، والأدلة المسموح باستخدامها، وما يجب أن يبقى خاصًّا، وحدود الإنفاق والنطاق ووقت انتهاء الصلاحية. حين يتغيّر معطى أساسي، نراجع الصلاحية قبل الاعتماد على الموافقة السابقة. الموافقة البشرية شرط في التصميم، والتحقّق من تطبيقها تقنيًا يعتمد على طريقة التنفيذ. وتبقى المعلومات المحميّة داخل المسارات المتخصّصة والمخوّلة.

GRAPH — الروابط والمسؤوليات. نربط المسألة التي أثارها الناس بأدلّتها وافتراضاتها والقرار وما يتأثّر به من إجراءات والتزامات، مع تحديد مسؤول بشري ومَن ينوب عنه. إرسال ملف لا يعني قبول المسؤولية. ويحتاج نقلها إلى قبول صريح ضمن صلاحية واضحة. حين يتغيّر معطى أساسي، نحدّد القرارات والالتزامات المتأثّرة التي ما زالت قائمة ونعيد التحقّق منها قبل مواصلة العمل المتأثّر بهذا التغيير. غياب رابط في السجلّ لا يثبت عدم تأثّر المسألة.

LOOP — التحقّق والمراجعة. نتحقّق بشكل منفصل من فهم المعنى، والبتّ في المسألة وأسباب القرار، وإيصال الردّ، والنتيجة أو الحاجة التي لم تُلبَّ. إرسال إشعار أو إغلاق بند إداري لا يثبت الوفاء بالالتزام. نُبقي مسارًا آمنًا للاعتراض وإعادة فتح المسألة عند ظهور شهادة جديدة أو تعذّر إيصال المساعدة أو تغيّر الافتراضات. ولا نعتبر الصمت على هاتف مشترك موافقة، ولا نفرض تواصلًا غير آمن.

تمثّل الأدوار السبعة في الموجز الأصلي توزيعًا واحدًا لمهام التنسيق ومراجعة المصادر والمعنى باللغتين وسهولة الوصول والشراكات والتمويل والاختبار؛ وتبقى الموافقة مسؤولية بشرية. يمكن تنظيم هذه الوظائف بطرق مختلفة دون اشتراط عدد معيّن من الوكلاء. نبدأ بما يعمل أصلًا داخل المؤسسة، ونستغني عن أي إجراء إضافي يؤخّر الحماية أو يكشف معلومات محميّة أو يحمّل الناس كلفة يمكن تجنّبها.

### العلاقة بالأبحاث السابقة

ومن المراجع الإنسانية ذات الصلة أيضًا المعيار الإنساني الأساسي (CHS، 2024)، ولا سيّما الالتزامات 5–7 المتعلقة بالتغذية الراجعة والشكاوى الآمنة، وتنسيق الدعم وتكييفه استنادًا إلى التعلّم؛ والمبادئ التوجيهية المشتركة بين الوكالات لإدارة الحالات وحماية الطفل (الطبعة الثانية، 2024)، بشأن المتابعة ومراجعة خطط الحالات ونقلها وإغلاقها وإعادة فتحها. هذه ممارسات قائمة نقارن بها HAA، وليست اعتمادًا لها أو دليلًا على فعاليتها.

هذه صياغة عملية تجمع أفكارًا من مجالات قائمة، ولا أدّعي ابتكار مفاهيم الالتزام أو تسليم المسؤولية أو تتبّع التبعيات أو رصد الالتزامات غير المنجزة. أوردتُ أعلاه مراجع عن هذه المجالات. يبقى السؤال البحثي مفتوحًا: هل تساعد مراجعة استمرارية الالتزامات على الحفاظ على ما بقي منها قائمًا عندما تتغيّر خطّة مُعتمدة، مقارنة بإجراءات العمل الجيّدة القائمة، ومن دون عبء إضافي غير مبرّر أو إبقاء التزامات انتهت لأسباب مشروعة؟ هذه الوثيقة تطرح البنية، ولا تُقدّم نتائج مقارنة تجريبية.

### سجلّ الإصدارات والاستشهاد

يبقى الموجز الأصلي باللغتين العربية والإنجليزية متاحًا ضمن سجلّ إصدارات المشروع.

يُستشهد بالموجز الأصلي والإصدار 0.2 كلّ على حدة، وفق تاريخ نشره ورابط نسخته المحدّدة. لا نغيّر تاريخ الموجز الأصلي أو نسبته إلى مؤلّفه.

Original architecture snapshot / السجلّ الأصلي: https://github.com/saddamsayyaleh/human-accountable-ai/tree/257bf397bc80012b9f569dc05804923e25505c1b
