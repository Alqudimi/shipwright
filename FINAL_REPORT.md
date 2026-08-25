# Shipwright — Final Delivery Report

## Project

**Shipwright** هو أداة CLI محلية لتحليل جاهزية مستودعات البرمجيات للإصدار. المشكلة التي يحلها هي تشتت إشارات الجودة بين README والاختبارات وCI والترخيص والتغليف والأمان؛ أما القيمة فهي تحويل هذه الإشارات إلى verdict واحد مدعوم بمسارات evidence، مع JSON وMarkdown وSARIF وpolicy-as-code.

Repository: https://github.com/Alqudimi/shipwright  
Release: https://github.com/Alqudimi/shipwright/releases/tag/v0.1.0  
Preview checkpoint: `manus-webdev://a8ad98fb`

## Why this project

أظهر تدقيق الحساب وجود قوة واضحة في Python وAI/security tooling وMCP وreproducibility، مع تكرار حديث في agent/MCP tools. لذلك تم استبعاد MCP scanner وpolicy gateway وagent replay جديدة. البحث قارن Shipwright مع OpenLineage وMarquez وDVC وMLflow ومنصات AI observability وأدوات MCP security؛ وخلص إلى أن الفجوة الأعلى قيمة للحساب هي منتج flagship يركز على release engineering وmaintainer experience وopen-source readiness، لا أداة agent أخرى.

## Engineering

المعمارية مقسمة إلى نماذج domain immutable في `shipwright_core/models.py`، وكاشفات deterministic في `detectors.py`، ومحرك orchestration وسياسات في `engine.py` و`policy.py`، ومحولات إخراج في `renderers.py`، وواجهة CLI في `cli.py`. النواة لا تنفذ كود المستودع المفحوص، ولا تشغل shell commands، ولا ترسل source عبر الشبكة، وتتعامل مع repository كـ untrusted input.

الـ stack هو Python 3.11+ وstdlib/TOML وHatchling وpytest وRuff وMypy، مع React 19 وTypeScript/Tailwind في واجهة التقرير البصرية. لم تُضف قاعدة بيانات أو خدمة خارجية لأن المنتج local-first، deterministic، وقابل للعمل offline. أضيفت سياسة `shipwright.toml` لتحديد minimum score وrequired checks. النواة قابلة للتوسع بإضافة detectors وrenderers وprovider adapters اختيارية دون تغيير عقد JSON.

## Implemented product

التنفيذ الحالي يفحص structure وdocumentation وtests وGitHub Actions وlicense وpackage metadata وsecret hygiene المحافظ. أوامر الاستخدام هي:

```bash
python -m pip install shipwright-readiness==0.1.0
shipwright inspect .
shipwright inspect . --format json --output report.json
shipwright inspect . --format sarif --output shipwright.sarif
shipwright gate .
```

واجهة Shipwright تعرض Evidence Ledger غير متماثل بهوية warm-paper وink وShipwright Copper، مع readiness verdict، score، filters، selected evidence drawer، responsive layout، favicon، وgenerated visual identity asset.

## Quality evidence

| Check | Result |
|---|---|
| Unit/integration tests | 6 passed |
| Coverage | 92.77% measured locally; threshold 85% |
| Ruff | Passed |
| Mypy strict | Passed |
| Python package build | Passed; sdist and wheel generated |
| Frontend build | Passed via `pnpm build` |
| CLI inspect | Passed; JSON report generated |
| CLI gate | Passed on the final repository |
| Clean clone | Passed from GitHub tag `v0.1.0`; install, tests, and gate passed |
| GitHub Actions | Passed on Python 3.11 and 3.12 |
| Security posture | No real secrets committed; conservative scan; no target-code execution |

The frontend build emitted a non-blocking bundle-size warning and a runtime-resolved `/manus-storage` asset notice. GitHub Actions emitted a non-blocking Node.js 20 deprecation annotation from upstream action versions; all quality jobs succeeded.

## GitHub

The repository is public at `Alqudimi/shipwright`, default branch `main`, with five commits and release `v0.1.0`. The actual push succeeded after using a separate `github` remote because the managed project reserves `origin` for internal storage. GitHub Actions run: https://github.com/Alqudimi/shipwright/actions/runs/31961586725 and conclusion was `success`.

Commits use meaningful messages: `feat(core): add evidence-backed readiness engine`, `docs(maintainer): add open source project foundation`, `feat(ui): build evidence ledger report viewer`, and `chore: ignore generated Python artifacts`.

## Documentation

The repository includes README, architecture documentation, policy example, CONTRIBUTING, CODE_OF_CONDUCT, SECURITY, CHANGELOG, LICENSE, GitHub Actions, and issue-ready project structure. The README explains the problem, contract, usage, architecture, security model, development commands, and roadmap without depending on a hosted service.

## Final assessment

كـ Senior Engineer، المشروع يثبت separation of concerns وtyped domain وpolicy boundaries واختبارات قابلة لإعادة التشغيل. كـ Open Source Maintainer، يحتوي على MIT license وcontribution/security guidance وCI وrelease. كـ Recruiter، يعرض منتجًا واضحًا يجمع CLI وsecurity وtesting وpackaging وfrontend evidence viewer. كـ GitHub User، يمكن clone/install/run المشروع من tag نظيف، والـ README يشرح أول مسار تشغيل خلال دقائق.

## Known limitations and next steps

المشروع v0.1.0 ولا يدّعي أنه بديل كامل لـ OpenSSF Scorecard أو secret scanners المتخصصة. الخطوة الطبيعية التالية هي إضافة detectors اختيارية لـ changelog وSPDX وdependency metadata وreproducible commands، ثم إضافة SARIF upload action وPR annotations بصلاحيات read-only افتراضيًا. كما ينبغي خفض حجم bundle عبر code splitting إذا تحولت الواجهة إلى تطبيق أكبر.

## References

[1]: https://openlineage.io/ "OpenLineage official project"
[2]: https://marquezproject.ai/ "Marquez official project"
[3]: https://dvc.org/ "DVC official project"
[4]: https://mlflow.org/docs/latest/ml/tracking/ "MLflow Tracking documentation"
[5]: https://arize.com/blog/best-ai-observability-tools-for-autonomous-agents-in-2026/ "AI agent observability comparison"
[6]: https://github.com/clay-good/agent-replay "agent-replay repository"
[7]: https://nordicapis.com/10-tools-for-securing-mcp-servers/ "MCP security tools comparison"


## Hardening addendum — v0.2.0

تمت مراجعة الحالة المنشورة وإضافة hardening عالي الأثر دون تغيير فلسفة local-first. أضيف `Dockerfile` يعمل بمستخدم غير root، و`.dockerignore`، وSecurity workflow مجدول وعلى pull requests باستخدام `pip-audit` و`zizmor --offline`. أُثبتت Actions على commit SHAs مع `persist-credentials: false`، وأصبح SARIF يحمل rule metadata وremediation help و`%SRCROOT%` locations المتوافقة مع عرض GitHub Code Scanning.

أضيفت قوالب Pull Request وbug وfeature، ووثيقة `docs/improvement-audit.md` التي تشرح لماذا يتكامل Shipwright مع OpenSSF Scorecard وzizmor بدل إعادة تنفيذ محركاتهما. ارتفعت التغطية المقاسة إلى **94.09%** مع 6 اختبارات ناجحة، ونجحت Ruff وstrict Mypy وبناء الحزمة و`pip-audit` وzizmor offline. نجحت GitHub Actions للـ CI والـ Security على commit `ab52c5c`، وتم نشر الإصدار [v0.2.0](https://github.com/Alqudimi/shipwright/releases/tag/v0.2.0).

اختبار Docker الفعلي تعذر فقط لأن sandbox لا يحتوي على Docker أو Podman أو Buildah؛ تم التحقق من Dockerfile و`.dockerignore` ثابتًا، ووُثّق هذا القيد في release notes بدل الادعاء بتشغيل لم يحدث.


## v0.3.x provenance verification addendum

أضيف في هذه الدورة مسار release provenance حقيقي إلى `.github/workflows/release.yml`. عند إنشاء v0.3.0 ظهر فشل فعلي في خطوة attestation بسبب غياب `predicate-type`. بعد إضافة SLSA predicate ظهر فشل ثانٍ لأن الاستخدام المباشر لـ `actions/attest` يتطلب `predicate` أو `predicate-path`. تم تشخيص ذلك من سجل GitHub، ثم استُبدل الاستخدام بالـ wrapper الرسمي المثبت `actions/attest-build-provenance`، ووُثّقت واجهة القرار في `docs/release.md`.

تم إنشاء v0.3.2 من commit `ed4f816` بعد نجاح CI وSecurity. تشغيل Release رقم `32262808931` نجح بالكامل: بناء الحزمة، رفع artifacts، وإنشاء attestation provenance. هذا هو أول تحقق فعلي مكتمل لمسار provenance، وليس مجرد فحص YAML أو ادعاء غير منفذ. كما نجحت تشغيلات CI وSecurity على نفس commit، ونجحت محليًا الاختبارات الستة بتغطية 94.09%، Ruff، strict Mypy، build، pip-audit، وzizmor offline.

القيود المتبقية: لم أختبر `gh attestation verify` على ملف wheel محليًا لأن artifact الناتج يعيش داخل GitHub Actions ولم يتم تنزيله إلى sandbox؛ لكن خطوة attestation نفسها نجحت في GitHub Actions. كما أن Docker runtime غير متوفر في البيئة، لذلك لا يوجد ادعاء بتشغيل container فعلي.


## v0.3.3 release-assets addendum

كشفت المراجعة الجديدة فجوة عملية: provenance كان ناجحًا، لكن artifacts لم تكن تُرفق بصفحة GitHub Release. أضيفت خطوة `gh release upload` مع `contents: write` مقيّدة إلى workflow release، ثم كشف `zizmor` template injection عالي الثقة بسبب إدخال GitHub context داخل `run`. تم إصلاحه بتمرير `github.ref_name` و`github.repository` عبر environment variables؛ بعد الإصلاح نجحت جميع بوابات الجودة محليًا، ونجح CI وSecurity على commit `d38283c` دون findings.

تم نشر v0.3.3 وتشغيل Release رقم `32378101520` بنجاح كامل: build، upload artifact، attestation، ثم attach assets إلى GitHub Release. تم تنزيل الملفين من GitHub فعليًا في sandbox للتحقق المستقل:

| Artifact | Size | SHA-256 |
| --- | ---: | --- |
| `shipwright_readiness-0.1.0-py3-none-any.whl` | 14,385 bytes | `4134fd50090b482dff26287633a8ba43d666177bf9e62e5056db32d618bdb9a4` |
| `shipwright_readiness-0.1.0.tar.gz` | 158,047 bytes | `c051cfdecbc1d590cce21618a18e318a64f7cb0a8e1beae2f1390586175d24a2` |

أصبح مسار الإصدار الآن قابلًا للاستخدام من منظور المستهلك: تنزيل مباشر من صفحة Release، provenance موقّع، وإمكانية التحقق عبر `gh attestation verify`. لم أعدّل أي مستودع قائم آخر، ولم تُستخدم أسرار طويلة العمر.


## v0.3.4 version-integrity addendum

كشف التدقيق أن إصدار GitHub v0.3.3 كان يرفق artifacts باسم `0.1.0` رغم أن tag كان `v0.3.3`. عولج السبب الجذري برفع metadata الحزمة إلى `0.3.4` وإضافة version guard إلى release workflow؛ يستخرج guard الإصدار من tag ويفشل قبل attestation أو upload إذا لم تتطابق أسماء wheel وsdist.

تم نشر v0.3.4 وتشغيل Release رقم `32408004567` بنجاح كامل: build، upload، `Validate artifact version matches tag`، attestation، وattach إلى GitHub Release. كما نجحت CI وSecurity على commit `1f7df8a`.

تم تنزيل artifacts من GitHub والتحقق منها مستقلًا:

| Artifact | Size | SHA-256 |
| --- | ---: | --- |
| `shipwright_readiness-0.3.4-py3-none-any.whl` | 14,386 bytes | `412715372797069cc2454401c808223d9d0360fecd87ec97ae13491f8f1c4e26` |
| `shipwright_readiness-0.3.4.tar.gz` | 159,018 bytes | `02612d84f37b4fa5a4e9af7134279f5ebedb846c53033523225d1cfd6c15f314` |

تم استخراج metadata من wheel نفسه وتأكدت القيم `Name: shipwright-readiness` و`Version: 0.3.4`. بذلك أصبح tag، package metadata، filenames، release assets، وprovenance متسقة في الإصدار الأخير.


## v0.3.5–v0.3.6 consumer-verification addendum

أضيفت بوابة تحقق مستقلة إلى release workflow باستخدام `gh attestation verify`. لا تكتفي البوابة بوجود provenance؛ بل تفرض المستودع وملف `.github/workflows/release.yml` بوصفه signer workflow، مع SLSA provenance predicate الافتراضي.

عند إصدار v0.3.5 كشف version guard أن `pyproject.toml` ما زال يحمل `0.3.4`، فأوقف workflow قبل attestation أو upload. هذه نتيجة فشل صحيحة ومقصودة تثبت أن الحارس يمنع artifact غير متسق؛ لم يتم تجاوزها أو إخفاؤها. عولج السبب برفع metadata إلى `0.3.6` وإصدار v0.3.6.

تم تشغيل Release رقم `32491153804` على commit `bc29f12` بنجاح كامل: build، upload artifact، version guard، attestation، attach assets، ثم `Verify artifact attestations as consumer` لكل من wheel وsdist. كما نجحت CI وSecurity على نفس commit.

تم تنزيل artifacts من GitHub والتحقق منها مستقلًا:

| Artifact | Size | SHA-256 |
| --- | ---: | --- |
| `shipwright_readiness-0.3.6-py3-none-any.whl` | 14,385 bytes | `16b2327d7acd22c3e36b3cef97e3beb289cd2cd7d0cc4e8be8665e1beef022c5` |
| `shipwright_readiness-0.3.6.tar.gz` | 159,779 bytes | `31a0088abc63b5b58f23298059df8ed656e38424be627100acb0ad816b3810a9` |

وقُرئت metadata من wheel نفسه: `Name: shipwright-readiness` و`Version: 0.3.6`. القيود المتبقية هي عدم نشر الحزمة إلى PyPI وعدم توفر Docker runtime في sandbox؛ لذلك لم أدّع تنفيذ هذين المسارين.


## v0.3.7 reproducible-build addendum

أضيف reproducible-build gate إلى release workflow. يضبط workflow قيمة `SOURCE_DATE_EPOCH=0`، يبني wheel وsdist مرتين، ثم يقارن manifests مرتبة من SHA-256 قبل attestation أو upload. يظل التحقق محدودًا ببيئة البناء المضبوطة ولا يثبت تلقائيًا قابلية إعادة بناء كل dependency الخارجية.

نجح Release workflow رقم `32577615811` على commit `1359beb` في جميع الخطوات: build، `Rebuild and compare artifacts`، upload، version guard، attestation، attach assets، وconsumer verification لكل artifact. كما نجحت CI وSecurity.

تم تنزيل artifacts من GitHub والتحقق منها مستقلًا:

| Artifact | Size | SHA-256 |
| --- | ---: | --- |
| `shipwright_readiness-0.3.7-py3-none-any.whl` | 14,384 bytes | `7be811628d97ef37539c201fa0fdc5375f6154a83138c747f4f04fcfb2342ec7` |
| `shipwright_readiness-0.3.7.tar.gz` | 160,625 bytes | `ef7f6ffb8df768062cd7b9d3a03da430f701ac46a8dee109bd871a04caf5ae28` |

تطابقت hashes المحلية لإعادة البناء مرتين مع hashes artifacts المنشورة. كما أكدت metadata داخل wheel القيم `Name: shipwright-readiness` و`Version: 0.3.7`.


## v0.3.8–v0.3.9 consumer-contract addendum

أضيف consumer smoke test إلى Release workflow. ينشئ الاختبار virtual environment نظيفًا، يثبت wheel المنشور، يشغّل `shipwright --help`، ثم ينفذ `shipwright gate` ويشترط verdict جاهزًا و`tool_version` مطابقًا للإصدار.

أثناء التحقق المحلي كشف الاختبار أن `AuditReport.tool_version` كان ثابتًا على `0.1.0` رغم أن package metadata أصبحت `0.3.8`. تم تشخيص السبب الجذري وتوحيد الإصدار عبر `shipwright_core.__version__`، ثم إصدار v0.3.9.

نجح Release workflow رقم `32644716740` على commit `bd5f946` في جميع الخطوات: build، reproducible rebuild، version guard، consumer installation smoke test، attestation، رفع الأصول، وconsumer verification. كما نجحت CI وSecurity.

تم نشر wheel وsdist باسم `0.3.9`، وتأكد smoke test من `tool_version: 0.3.9` وverdict `ready`. يبقى عدم نشر الحزمة إلى PyPI وعدم توفر Docker runtime في البيئة قيدين معروفين وموثقين.


## v0.4.4 final release addendum

تم إغلاق دورة hardening الأخيرة بإصدار **v0.4.4** بعد معالجة فشلين حقيقيين ومختلفين في GitHub Actions. في v0.4.2 كان تطبيع CycloneDX يكتب literal `\\n` بعد JSON، فرفضت attestation الملف برسالة `Unexpected non-whitespace character after JSON`. في v0.4.3 أصبح SBOM صالحًا ونجح `Attest SBOM` والرفع، لكن consumer verifier حاول فحص `shipwright-sbom.cdx.json` كأنه SLSA build-provenance artifact، فنتج HTTP 404. عولج ذلك في v0.4.4 بتقييد verifier إلى wheel وsdist فقط، مع إبقاء SBOM في مسار attestation الخاص به.

تم نشر الإصدار من commit `6075fbd` ونجحت التشغيلات التالية:

| Check | Result |
|---|---|
| Release workflow | Success — run [32739023944](https://github.com/Alqudimi/shipwright/actions/runs/32739023944) |
| CI | Success — run [32739023986](https://github.com/Alqudimi/shipwright/actions/runs/32739023986) |
| Security | Success — run [32739024000](https://github.com/Alqudimi/shipwright/actions/runs/32739024000) |
| Reproducible build | Passed twice with `SOURCE_DATE_EPOCH=0` |
| Version guard | Passed for `0.4.4` |
| Consumer smoke test | Passed; installed `tool_version` is `0.4.4` and verdict is ready |
| Build provenance | Passed for wheel and sdist; consumer verification passed |
| SBOM attestation | Passed with deterministic CycloneDX UUID5 `serialNumber` |
| Release assets | Published wheel, sdist, and `shipwright-sbom.cdx.json` |

الروابط النهائية: [المستودع](https://github.com/Alqudimi/shipwright)، [الإصدار v0.4.4](https://github.com/Alqudimi/shipwright/releases/tag/v0.4.4)، و[سجل Release workflow](https://github.com/Alqudimi/shipwright/actions/runs/32739023944). الأصول المنشورة هي `shipwright_readiness-0.4.4-py3-none-any.whl` بحجم 14,394 bytes، و`shipwright_readiness-0.4.4.tar.gz` بحجم 163,208 bytes، و`shipwright-sbom.cdx.json` بحجم 5,078 bytes.

التحقق المحلي الأخير قبل الإصدار مرّ عبر 6 اختبارات بتغطية 94.12%، Ruff، strict Mypy، بناء الحزمة، pip-audit، وzizmor offline. لا يزال القيد الموثق قائمًا: لم يتم نشر الحزمة إلى PyPI، ولا يتوفر Docker runtime في sandbox؛ لذلك لا يُدّعى تحقق هذين المسارين.

## Final checkpoint status

تم تثبيت حالة المشروع بعد الإصدار v0.4.4 في commit `6075fbd`. نسخة الواجهة/المشروع الحالية محفوظة عبر checkpoint إدارة المشروع بعد اكتمال هذا التحديث.


## Account audit and final product review — 2026-08-25

أُعيد تدقيق الحساب والبيئة قبل إعلان الاكتمال. يحتوي الحساب على **115 مستودعًا**: 103 عامة، و12 خاصة، و8 forks. أكثر اللغات حضورًا هي Python (45 مستودعًا)، TypeScript (18)، HTML (15)، JavaScript (10)، وJupyter Notebook (6). هذا يجعل Shipwright إضافة منطقية لأنها تستثمر قوة Python الموجودة، لكنها تضيف محورًا أكثر نضجًا في release engineering وsoftware supply chain وmaintainer experience بدل تكرار CRUD أو مشروع AI عام.

المستودع العام هو [Alqudimi/shipwright](https://github.com/Alqudimi/shipwright)، وفرعه الافتراضي `main`، ووصفه الحالي هو “Evidence-backed repository release readiness for maintainers”. أضيفت topics دقيقة وقابلة للاكتشاف: `release-engineering`, `repository-health`, `software-supply-chain`, `reproducible-builds`, `python`, `cli`, `sarif`, `open-source`, و`security-tools`. لا توجد branch protection rules حاليًا، وهي فرصة إدارة GitHub مستقبلية وليست عيبًا في مسار بناء المنتج نفسه.

البحث التنافسي المحدث قارن Shipwright مع OpenSSF Scorecard، وRepository Release Readiness Checker، ومجموعة repo-audit في GitHub. النتيجة ليست إعادة اختيار الفكرة: Scorecard متخصص في security heuristics وaggregate security scores، بينما الأدوات الأصغر تثبت الطلب على read-only release checks. قيمة Shipwright الفارقة هي ربط evidence المحلي بقرار إصدار قابل للتدقيق ثم امتداده إلى artifact version integrity، reproducible builds، consumer smoke testing، signed provenance، وSBOM attestation منفصلة. تم توثيق البحث في `docs/improvement-audit.md` مع مراجع مباشرة.

تمت مراجعة README وdocs وCI/security workflows والكود. أُضيف في README قسم الإصدار الحالي v0.4.4، تنزيل wheel، ومثال consumer verification. وصُححت `docs/release.md` لتصف بدقة أن provenance verifier يفحص wheel وsdist فقط، بينما CycloneDX له SBOM predicate مستقل. كما أُضيف `audit/` إلى `.gitignore` لمنع نشر مخرجات تدقيق الحساب المحلية.

التحقق النهائي المحلي مرّ عبر 6 اختبارات بتغطية 94.12%، Ruff، strict Mypy، بناء wheel وsdist مرتين مع تطابق SHA-256، تثبيت wheel في clean virtual environment، consumer gate بنتيجة `ready` و`tool_version` 0.4.4، `pnpm build`، `pip-audit`، `zizmor --offline` بلا findings، وYAML parsing للـworkflows. تحذيرا build غير الحاجزين هما bundle JavaScript أكبر من 500 kB وasset `/manus-storage` يُحل وقت التشغيل؛ لا يؤثران في Python CLI أو release pipeline.

## References

[1]: https://github.com/ossf/scorecard "OpenSSF Scorecard repository"
[2]: https://scorecard.dev/ "OpenSSF Scorecard official site"
[3]: https://github.com/loganpendragonmultiverse/repository-release-readiness-checker/blob/main/README.md "Repository Release Readiness Checker README"
[4]: https://github.com/topics/repo-audit "GitHub repo-audit topic"
