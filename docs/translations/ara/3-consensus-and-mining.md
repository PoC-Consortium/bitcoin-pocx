[→ السابق: صيغة الرسم](2-plot-format.md) | [📘 جدول المحتويات](index.md) | [التالي: تعيينات الصياغة →](4-forging-assignments.md)

---

# الفصل الثالث: إجماع وعملية تعدين Bitcoin-PoCX

المواصفات التقنية الكاملة لآلية إجماع PoCX (الجيل التالي من إثبات السعة) وعملية التعدين المدمجة في Bitcoin Core.

---

## جدول المحتويات

1. [نظرة عامة](#نظرة-عامة)
2. [بنية الإجماع](#بنية-الإجماع)
3. [عملية التعدين](#عملية-التعدين)
4. [التحقق من الكتلة](#التحقق-من-الكتلة)
5. [نظام التعيين](#نظام-التعيين)
6. [نشر الشبكة](#نشر-الشبكة)
7. [التفاصيل التقنية](#التفاصيل-التقنية)
8. [الملحق: مواصفات الخوارزميات](#الملحق-مواصفات-الخوارزميات)

---

## نظرة عامة

يُنفذ Bitcoin-PoCX آلية إجماع إثبات السعة الخالصة كبديل كامل لإثبات العمل في Bitcoin. هذه سلسلة جديدة بدون متطلبات توافق عكسي.

**الخصائص الرئيسية:**
- **كفاءة الطاقة:** التعدين يستخدم ملفات رسم مُولّدة مسبقاً بدلاً من التجزئة الحسابية
- **مواعيد نهائية مثنية:** تحويل التوزيع (أسي→Weibull، shape k=3) يقلل تباين وقت الكتلة مع الحفاظ على متوسط 120 ثانية
- **دعم التعيين:** يمكن لمالكي الرسم تفويض حقوق الصياغة لعناوين أخرى
- **تكامل C++ أصلي:** خوارزميات التشفير منفذة بـ C++ للتحقق من الإجماع

**تدفق التعدين:**
```
مُعدّن خارجي → get_mining_info → حساب Nonce → submit_nonce →
طابور الصياغة → انتظار الموعد النهائي → صياغة الكتلة → نشر الشبكة →
التحقق من الكتلة → توسيع السلسلة
```

---

## بنية الإجماع

### هيكل الكتلة

كتل PoCX توسّع هيكل كتلة Bitcoin بحقول إجماع إضافية:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // بذرة الرسم (32 بايت)
    std::array<uint8_t, 20> account_id;       // عنوان الرسم (hash160 20 بايت)
    uint32_t compression;                     // مستوى التحجيم؛ يجب أن يقع ضمن [الأدنى، المستهدف] لارتفاع الكتلة (1-2 حالياً، 7 كحد أقصى)
    uint64_t nonce;                           // nonce التعدين (64-bit)
    uint64_t quality;                         // الجودة المُدّعاة (مخرج تجزئة PoC)
};

class CBlockHeader {
    // حقول Bitcoin القياسية
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // حقول إجماع PoCX (تحل محل nBits و nNonce)
    int nHeight;                              // ارتفاع الكتلة (تحقق بدون سياق)
    uint256 generationSignature;              // توقيع التوليد (إنتروبيا التعدين)
    uint64_t nBaseTarget;                     // معلمة الصعوبة (صعوبة عكسية)
    PoCXProof pocxProof;                      // إثبات التعدين

    // حقول توقيع الكتلة
    std::array<uint8_t, 33> vchPubKey;        // مفتاح عام مضغوط (33 بايت)
    std::array<uint8_t, 65> vchSignature;     // توقيع مضغوط (65 بايت)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // المعاملات
};
```

**ملاحظة:** التوقيع (`vchSignature`) مستبعد من حساب تجزئة الكتلة لمنع القابلية للتغيير.

**التنفيذ:** `src/primitives/block.h`

### توقيع التوليد

توقيع التوليد يخلق إنتروبيا التعدين ويمنع هجمات الحساب المسبق.

**الحساب:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**كتلة التكوين:** تستخدم توقيع توليد أولي مُشفّر

**التنفيذ:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (يُستدعى من `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### الهدف الأساسي (الصعوبة)

الهدف الأساسي هو معكوس الصعوبة - قيم أعلى تعني تعدين أسهل.

**خوارزمية التعديل:**
- هدف وقت الكتلة: 120 ثانية (جميع الشبكات)
- فترة التعديل: كل كتلة
- يستخدم المتوسط المتحرك للأهداف الأساسية الأخيرة
- محدود لمنع تقلبات الصعوبة الشديدة

**التنفيذ:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (يُحسب في `src/node/blockstorage.cpp` عند إنشاء مدخلة فهرس الكتلة ويُخزَّن مؤقتاً في `CBlockIndex::nNextBaseTarget`)؛ حجم النافذة في `src/consensus/params.h`

### مستويات التحجيم

يدعم PoCX إثبات العمل القابل للتحجيم في ملفات الرسم من خلال مستويات التحجيم (Xn).

في الكود وحقول RPC وأسماء الأخطاء يُسمى مستوى التحجيم *compression* (`compression`، `minimum_compression_level`، `nPoCXMinCompression`). الكلمتان تعنيان الشيء نفسه.

**الحدود الديناميكية:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // الحد الأدنى المقبول
    uint32_t nPoCXTargetCompression;  // المستوى الموصى به
};
```

**جدول زيادة التحجيم:**
- عند التنصيفات 1، 3، 7، 15، 31 (السنوات 4، 12، 28، 60، 124 تقريباً) يرتفع كل من المستوى الأدنى والمستوى المستهدف بمقدار 1
- يحافظ على هامش الأمان بين تكاليف إنشاء الرسم والبحث
- أقصى مستوى تحجيم: 7 (المستهدف = الحد الأدنى + 1، مع توقف الحد الأدنى عند 6)

**التنفيذ:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## عملية التعدين

### 1. استرجاع معلومات التعدين

**أمر RPC:** `get_mining_info`

**العملية:**
1. استدعاء `GetNewBlockContext(chainman)` لجلب حالة سلسلة الكتل الحالية
2. حساب حدود الضغط الديناميكية للارتفاع الحالي
3. إرجاع معلمات التعدين

**الاستجابة:**
```json
{
  "generation_signature": "abc123...",
  "base_target": 18325193796,
  "height": 12345,
  "block_hash": "def456...",
  "target_quality": 18446744073709551615,
  "minimum_compression_level": 1,
  "target_compression_level": 2
}
```

تُعرض هنا الحقول الخاصة بـ PoCX فقط. تحمل الاستجابة أيضاً حقول `getmininginfo` القياسية: `blocks`، `pooledtx`، `blockmintxfee`، `chain`، `warnings`، واختيارياً `currentblockweight`، `currentblocktx`، `signet_challenge`.

**التنفيذ:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**ملاحظات:**
- `cs_main` محتجز طوال مدة الاستدعاء
- `target_quality` هو دائماً القيمة القصوى لـ uint64 (غير مستخدم)
- `block_hash` هو تجزئة رأس السلسلة؛ يجب إعادته في `submit_nonce` وهو مؤشر القِدم

### 2. التعدين الخارجي

**مسؤوليات المُعدّن الخارجي:**
1. قراءة ملفات الرسم من القرص
2. حساب scoop بناءً على توقيع التوليد والارتفاع
3. إيجاد nonce بأفضل موعد نهائي
4. الإرسال للعقدة عبر `submit_nonce`

**صيغة ملف الرسم:**
- مبنية على صيغة POC2 (Burstcoin)
- معززة بإصلاحات أمنية وتحسينات قابلية التحجيم

**تنفيذ المُعدّن:** خارجي (مثلاً، مبني على Scavenger)

### 3. إرسال والتحقق من Nonce

**أمر RPC:** `submit_nonce`

**المعلمات:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (optional)
```

- `raw_quality` استرشادي: تعيد العقدة حساب الجودة ولا تستخدم القيمة المُرسلة
- `coinbase_outputs` تقسيم اختياري لمدفوعات المجمع، مصفوفة من `{address, amount_sat}`

**النتيجة:** `{ "raw_quality": ..., "poc_time": ... }` (الجودة المحسوبة ووقت الصياغة المثني بالثواني)

**تدفق التحقق (ترتيب محسّن):**

#### الخطوة 1: التحقق السريع من الصيغة
```cpp
// معرف الحساب: 40 حرف hex = 20 بايت
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// البذرة: 64 حرف hex = 32 بايت
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### الخطوة 2: استحواذ السياق
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// يُرجع: height, generation_signature, base_target, block_hash
```

**القفل:** يُؤخذ `cs_main` لفترة وجيزة أثناء استحواذ السياق والتحقق من المحفظة

#### الخطوة 3: التحقق من السياق
```cpp
// فحص الارتفاع
if (height != context.height) reject;

// فحص تجزئة الكتلة
if (block_hash != context.block_hash) reject;

// فحص توقيع التوليد
if (submitted_gen_sig != context.generation_signature) reject;

// فحص الهدف الأساسي
if (base_target != context.base_target) reject;
```

#### الخطوة 4: التحقق من المحفظة
```cpp
// تحديد المُوقّع الفعال (مع مراعاة التعيينات)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// فحص كل محفظة مُحمّلة بحثاً عن المفتاح الخاص للمُوقّع الفعال
// haveAccountKey() تُرجع Available أو Locked أو Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**دعم التعيين:** قد يُعيّن مالك الرسم حقوق الصياغة لعنوان آخر. يجب أن تملك المحفظة مفتاح المُوقّع الفعال، ليس بالضرورة مالك الرسم. تكفي محفظة واحدة يتوفر فيها المفتاح؛ ويُبلَّغ عن المحفظة المقفلة بشكل منفصل ليتمكن المشغّل من فتحها.

#### الخطوة 5: التحقق من الضغط
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### الخطوة 6: التحقق من الإثبات
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 بايت
    block_height,
    nonce,
    seed,                // 32 بايت
    compression,
    &result             // المخرج: quality
);
```

**الخوارزمية:**
1. فك تشفير توقيع التوليد من hex
2. حساب الجودة عند مستوى الضغط المحدد
3. حساب الموعد النهائي الخام = quality / base_target (بدون فحص عتبة)
4. إرجاع قيمة الجودة الخام

**التنفيذ:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### الخطوة 7: حساب ثني الوقت
```cpp
// الموعد النهائي الخام المُعدّل للصعوبة (بالثواني)
uint64_t raw_deadline = quality / base_target;

// الموعد النهائي المثني (بالثواني)، يُعاد للمُعدّن باسم poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**صيغة ثني الوقت:**
```
Y = scale * (X^(1/3))
حيث:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**الغرض:** يحوّل التوزيع الأسي إلى توزيع Weibull (shape k=3). الحلول الجيدة جداً تُصاغ لاحقاً (فيكون للشبكة وقت لمسح أقراصها) والحلول الضعيفة تُصاغ أبكر. هذا يقصّر الكتل الطويلة مع الحفاظ على متوسط 120 ثانية.

**التنفيذ:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### الخطوة 8: الإرسال للصائغ
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // مؤشر القِدم الوحيد
    coinbase_outputs  // تقسيم اختياري لمدفوعات المجمع (فارغ = مخرج واحد)
);
```

**تصميم قائم على الطابور:**
- الإرسال يُضاف للطابور (يُرفض إذا امتلأ الطابور — `MAX_QUEUE_SIZE` = 1000، الخطأ `"Submission queue is full, please try again later"`)
- RPC يعود فوراً
- خيط العامل يعالج بشكل غير متزامن

**التنفيذ:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. معالجة طابور الصائغ

**البنية:**
- خيط عامل واحد مستمر
- طابور إرسال FIFO
- حالة الصياغة محمية بـ `m_forging_mutex` (يكتبها خيط العامل، ويقرؤها رد نداء الصياغة الدفاعية من التحقق)
- `cs_main` يُؤخذ لفترة وجيزة فقط، ولا يُحتجز أبداً أثناء الانتظار

**الحلقة الرئيسية لخيط العامل:**
```cpp
while (!shutdown) {
    // 1. طلب صياغة دفاعية (أعلى أولوية)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. التحقق من الإرسالات المُطابورة
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. انتظار الموعد النهائي أو إرسال جديد
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // يستيقظ كل 30 ثانية على الأقل
    }
}
```

**الصياغة الدفاعية:** عند وصول كتلة منافسة لنفس رأس السلسلة، يستدعي التحقق `TryDefensiveForge()` عبر رد نداء مُسجَّل. إذا كانت جودة الحل المحلي أفضل (أقل)، يصوغ العامل فوراً بدلاً من انتظار موعده النهائي، وتُرفض الكتلة الواردة بـ `"pocx-defensive-forge"`. راجع [الفصل الخامس: مزامنة الوقت والأمان](5-timing-security.md#آلية-الصياغة-الدفاعية).

**منطق ProcessSubmission:**
```
1. الحصول على سياق جديد: GetNewBlockContext(*chainman)

2. فحص القِدم (تجاهل صامت):
   - عدم تطابق block_hash → تجاهل (يغطي الارتفاع وتوقيع التوليد وإعادة التنظيم)

3. حساب الموعد النهائي المثني:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. مقارنة الجودة (الأقل = الأفضل):
   - إذا كانت الجودة >= الأفضل الحالي لنفس رأس السلسلة → تجاهل

5. تحديث حالة الصياغة:
   - إيقاف الصياغة الجارية (إذا وُجد أفضل)
   - تخزين: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - حساب: forge_time = tip_block_time + deadline
   - تخزين تجزئة رأس السلسلة لكشف إعادة التنظيم
```

**التنفيذ:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. انتظار الموعد النهائي وصياغة الكتلة

**WaitForDeadlineOrNewSubmission:**

**شروط الانتظار:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**عند الوصول للموعد النهائي - التحقق من السياق الجديد:**
```
1. الحصول على السياق الحالي: GetNewBlockContext(*chainman)

2. التحقق من تجزئة رأس السلسلة (يغطي الارتفاع وتوقيع التوليد وإعادة التنظيم):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. حالة حافة الهدف الأساسي:
   if (forging_base_target != current_base_target) {
       // إعادة حساب الموعد النهائي مع الهدف الأساسي الجديد
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // انتظار مرة أخرى
   }

4. كل شيء صالح → ForgeBlock()
```

**عملية ForgeBlock:**

```
1. تحديد المُوقّع الفعال (دعم التعيين):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. إنشاء سكريبت coinbase:
   coinbase_script = P2WPKH(effective_signer);  // يدفع للمُوقّع الفعال

3. إنشاء قالب الكتلة:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. تقسيم اختياري لمدفوعات المجمع:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // الباقي للمُوقّع الفعال

5. إضافة إثبات PoCX:
   block.pocxProof.account_id = plot_address;    // عنوان الرسم الأصلي
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. إعادة حساب جذر ميركل:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. الصياغة الدفاعية فقط: تقديم nTime إلى الموعد النهائي الأصلي (قبل التوقيع)

8. توقيع الكتلة (wallet->signPoCXBlock):
   // استخدام مفتاح المُوقّع الفعال (قد يختلف عن مالك الرسم)
   block.vchPubKey = effective_signer_pubkey;    // يُضبط أولاً، فتجزئة الكتلة تشمله
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. الإرسال للسلسلة:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. معالجة النتيجة:
   if (accepted) {
       log_success();
       reset_forging_state();  // جاهز للكتلة التالية
   } else {
       log_failure();
       reset_forging_state();
   }
```

**التنفيذ:**
- التنسيق: `src/pocx/mining/scheduler.cpp:ForgeBlock()`، `SubmitForgedBlock()`
- الخطوات 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- التوقيع: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`، `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**قرارات التصميم الرئيسية:**
- Coinbase يدفع للمُوقّع الفعال افتراضياً (مخرج واحد، يحترم التعيينات)؛ تقسيم `coinbase_outputs` الاختياري يدفع للمخرجات المُدرجة ويرسل الباقي للمُوقّع الفعال. وجهة coinbase غير مفروضة بالإجماع
- الإثبات يحتوي عنوان الرسم الأصلي (للتحقق)
- التوقيع من مفتاح المُوقّع الفعال (إثبات الملكية)
- إنشاء القالب يتضمن معاملات mempool تلقائياً

---

## التحقق من الكتلة

### تدفق التحقق من الكتل الواردة

عند استلام كتلة من الشبكة أو إرسالها محلياً، تخضع للتحقق في مراحل متعددة:

### المرحلة 1: التحقق من الرأس (CheckBlockHeader)

**التحقق بدون سياق:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**تحقق PoCX (عند تعريف ENABLE_POCX، وتفعيل fCheckPOW، والارتفاع > 0):**

1. **التحقق من التوقيع**: التحقق من توقيع الكتلة عبر `VerifyPoCXBlockCompactSignature()` (الخطأ: `"bad-pocx-sig"`)
2. **فحص نطاق الضغط**: التحقق من أن `compression` ضمن الحدود المُرجعة من `GetPoCXCompressionBounds()` (الخطأ: `"bad-pocx-compression"`)
3. **إثبات السعة**: التحقق الكامل من إثبات PoC عبر `ValidateProofOfCapacity()` (الخطأ: `"bad-pocx-proof"`)
4. **تطابق الجودة**: يجب أن تطابق الجودة المُرسلة الجودة المحسوبة (الخطأ: `"bad-pocx-quality-mismatch"`)

تُتخطى الخطوتان 3 و4 عند تفعيل `skip_pocx_proof`، أي عندما يكون إثبات رأس الكتلة قد جرى التحقق منه مسبقاً (التحقق الدفعي أثناء مزامنة رؤوس الكتل، `src/pocx/consensus/batch_validation.cpp`). على regtest يُقبل بدلاً منهما إثبات اصطناعي حتمي (`fPoCXAllowSyntheticRegtestProof`، `src/pocx/regtest/proof.cpp`).

**التنفيذ:** `src/validation.cpp:CheckBlockHeader()`، `src/pocx/consensus/signature.cpp`، `src/pocx/consensus/proof.cpp`

### المرحلة 2: التحقق من الكتلة (CheckBlock)

**يتحقق من:**
- صحة جذر ميركل
- صلاحية المعاملات
- متطلبات Coinbase
- حدود حجم الكتلة
- قواعد إجماع Bitcoin القياسية

**التنفيذ:** `src/validation.cpp:CheckBlock()`

### المرحلة 3: التحقق السياقي من الرأس (ContextualCheckBlockHeader)

**التحقق الخاص بـ PoCX:**

```cpp
#ifdef ENABLE_POCX
    // الخطوة 1: التحقق من ارتفاع الكتلة
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // الخطوة 2: التحقق من توقيع التوليد
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // الخطوة 3: التحقق من الهدف الأساسي
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // الخطوة 4: الطابع الزمني ليس بعيداً جداً في المستقبل (MAX_FUTURE_BLOCK_TIME = 15 ثانية)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // الخطوة 5: الطابع الزمني لا يرجع إلى الوراء
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // الخطوة 6: التحقق من توقيت الموعد النهائي (الموعد النهائي المثني <= الوقت المنقضي)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // الخطوة 7: الصياغة الدفاعية (ليست قاعدة صلاحية، ولا يُعاقَب القرين)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**خطوات التحقق:**
1. **الارتفاع:** يجب أن يساوي الارتفاع السابق + 1
2. **توقيع التوليد:** يجب أن يطابق القيمة المحسوبة من الكتلة السابقة
3. **الهدف الأساسي:** يجب أن يطابق القيمة المحسوبة مسبقاً من الكتلة السابقة
4. **حد المستقبل:** الطابع الزمني يسبق الساعة المحلية بـ 15 ثانية على الأكثر
5. **زمن غير متناقص:** الطابع الزمني ليس أسبق من طابع الكتلة السابقة
6. **توقيت الموعد النهائي:** يجب أن يكون الموعد النهائي المثني ≤ الوقت المنقضي
7. **الصياغة الدفاعية:** تُرفض الكتلة إذا كان الصائغ المحلي يملك حلاً أفضل لنفس رأس السلسلة (راجع [الفصل الخامس](5-timing-security.md#آلية-الصياغة-الدفاعية))

**التنفيذ:** `src/validation.cpp:ContextualCheckBlockHeader()`

### المرحلة 4: اتصال الكتلة (ConnectBlock)

**التحقق السياقي الكامل:**

```cpp
#ifdef ENABLE_POCX
    // التحقق الموسع من التوقيع مع دعم التعيين
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**التحقق الموسع من التوقيع:**
1. تنفيذ التحقق الأساسي من التوقيع
2. استخراج معرف الحساب من pubkey المسترد
3. الحصول على المُوقّع الفعال لعنوان الرسم: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. التحقق من تطابق حساب pubkey مع المُوقّع الفعال

**منطق التعيين:**
```cpp
// دالة خالصة: المُستدعي يحلّ التعيين عبر
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) ويمرّره إليها
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // إرجاع المُوقّع المُعيّن
    }

    return plotAddress;  // لا تعيين - مالك الرسم يُوقّع
}
```

**التنفيذ:**
- الاتصال: `src/validation.cpp:ConnectBlock()`
- التحقق الموسع: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- منطق التعيين: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### المرحلة 5: تفعيل السلسلة

**تدفق ProcessNewBlock:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → التحقق والتخزين على القرص
    2. ActivateBestChain → تحديث رأس السلسلة إذا كانت هذه أفضل سلسلة
    3. إخطار الشبكة بالكتلة الجديدة
```

**التنفيذ:** `src/validation.cpp:ProcessNewBlock()`

### ملخص التحقق

**مسار التحقق الكامل:**
```
استلام الكتلة
    ↓
CheckBlockHeader (التوقيع، الضغط، إثبات PoC، تطابق الجودة)
    ↓
CheckBlock (المعاملات، ميركل)
    ↓
ContextualCheckBlockHeader (الارتفاع، توقيع التوليد، الهدف الأساسي، الموعد النهائي)
    ↓
ConnectBlock (التوقيع الموسع مع التعيينات، انتقالات الحالة)
    ↓
ActivateBestChain (معالجة إعادة التنظيم، توسيع السلسلة)
    ↓
نشر الشبكة
```

---

## نظام التعيين

### نظرة عامة

تسمح التعيينات لمالكي الرسم بتفويض حقوق الصياغة لعناوين أخرى مع الحفاظ على ملكية الرسم.

**حالات الاستخدام:**
- تعدين المجمعات (الرسومات تُعيّن لعنوان المجمع)
- التخزين البارد (مفتاح التعدين منفصل عن ملكية الرسم)
- التعدين متعدد الأطراف (بنية تحتية مشتركة)

### بنية التعيين

**تصميم OP_RETURN فقط:**
- التعيينات مُخزّنة في مخرجات OP_RETURN (لا UTXO)
- لا متطلبات إنفاق (لا غبار، لا رسوم للاحتفاظ)
- مُتتبّعة في حالة CCoinsViewCache الموسعة
- مُفعّلة بعد فترة تأخير (افتراضي: 30 كتلة؛ 4 على regtest)

**حالات التعيين:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // لا تعيين موجود
    ASSIGNING = 1,   // التعيين في انتظار التفعيل (فترة التأخير)
    ASSIGNED = 2,    // التعيين نشط، الصياغة مسموحة
    REVOKING = 3,    // الإلغاء في الانتظار (فترة التأخير، لا يزال نشطاً)
    REVOKED = 4      // الإلغاء مكتمل، التعيين لم يعد نشطاً
};
```

### إنشاء التعيينات

**صيغة المعاملة:**
```cpp
Transaction {
    inputs: [...]  // مدخل P2WPKH واحد على الأقل من عنوان الرسم (يثبت الملكية)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // push واحد من 44 بايت (ASSIGNMENT_MARKER)
    ]
}
```

**قواعد التحقق:**
1. يجب أن يكون المدخل موقّعاً من مالك الرسم (يثبت الملكية): مدخل P2WPKH من عنوان الرسم موقّع بـ SIGHASH_ALL الخالص
2. OP_RETURN يحتوي بيانات تعيين صالحة
3. يجب أن يكون الرسم UNASSIGNED أو REVOKED
4. لا تعيينات معلقة مكررة في mempool، وتعيين واحد على الأكثر لكل رسم في الكتلة
5. رسوم معاملة دنيا مدفوعة

**التفعيل:**
- يصبح التعيين ASSIGNING عند ارتفاع التأكيد
- يصبح ASSIGNED بعد فترة التأخير (4 كتل regtest، 30 كتلة mainnet)
- التأخير يمنع إعادة التعيين السريعة أثناء سباقات الكتل

**التنفيذ:** `src/pocx/assignments/opcodes.h`، التحقق في ConnectBlock

### إلغاء التعيينات

**صيغة المعاملة:**
```cpp
Transaction {
    inputs: [...]  // مدخل P2WPKH واحد على الأقل من عنوان الرسم (يثبت الملكية)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // push واحد من 24 بايت (REVOCATION_MARKER)
    ]
}
```

**قواعد التحقق:**
1. نفس إثبات الملكية المطلوب للتعيينات
2. يجب أن يكون الرسم ASSIGNED (الخطأ: `"cannot-revoke-inactive"`)؛ لا يمكن إلغاء تعيين ما زال في فترة تأخير التفعيل
3. إلغاء واحد على الأكثر لكل رسم في الكتلة، وليس في نفس الكتلة التي تحتوي تعييناً لذلك الرسم

**التأثير:**
- تنتقل الحالة إلى REVOKING
- بعد `nForgingRevocationDelay` كتلة (720 على mainnet، 8 على regtest)، تنتقل إلى REVOKED
- مالك الرسم يمكنه الصياغة مجدداً بعد أن يصبح الإلغاء نافذاً
- يمكن إنشاء تعيين جديد بعد ذلك

### التحقق من التعيين أثناء التعدين

**تحديد المُوقّع الفعال:**
```cpp
// في التحقق من submit_nonce
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// في صياغة الكتلة
coinbase_script = P2WPKH(effective_signer);  // المكافأة تذهب هنا افتراضياً

// في توقيع الكتلة
signature = effective_signer_key.SignCompact(hash);  // يجب التوقيع بالمُوقّع الفعال
```

**التحقق من الكتلة:**
```cpp
// في VerifyPoCXBlockCompactSignature (موسع)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**الخصائص الرئيسية:**
- الإثبات يحتوي دائماً عنوان الرسم الأصلي
- يجب أن يكون التوقيع من المُوقّع الفعال
- Coinbase يدفع للمُوقّع الفعال افتراضياً (تقسيم `coinbase_outputs` اختياري، والباقي للمُوقّع الفعال؛ غير مفروض بالإجماع)
- التحقق يستخدم حالة التعيين عند ارتفاع الكتلة

---

## نشر الشبكة

### إعلان الكتلة

**بروتوكول P2P القياسي لـ Bitcoin:**
1. الكتلة المُصاغة تُرسل عبر `ProcessNewBlock()`
2. الكتلة تُحقق وتُضاف للسلسلة
3. إخطار الشبكة: `m_options.signals->BlockConnected()`
4. طبقة P2P تبث الكتلة للأقران

**التنفيذ:** معالجة الشبكة القياسية لـ Bitcoin Core

### ترحيل الكتلة

**الكتل المضغوطة (BIP 152):**
- تُستخدم لنشر الكتل الفعال
- معرفات المعاملات فقط تُرسل مبدئياً
- الأقران يطلبون المعاملات المفقودة

**ترحيل الكتلة الكامل:**
- احتياطي عندما تفشل الكتل المضغوطة
- بيانات الكتلة الكاملة تُنقل

### إعادة تنظيم السلسلة

**معالجة إعادة التنظيم:**
```cpp
// في خيط عامل الصائغ
if (current_tip_hash != stored_tip_hash) {
    // كُشفت إعادة تنظيم السلسلة
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**مستوى سلسلة الكتل:**
- معالجة إعادة التنظيم القياسية لـ Bitcoin Core
- أفضل سلسلة تُحدد بـ chainwork
- الكتل المنفصلة تُعاد لـ mempool

---

## التفاصيل التقنية

### منع الجمود

**نمط جمود ABBA (ممنوع):**
```
الخيط A: cs_main → cs_wallet
الخيط B: cs_wallet → cs_main
```

**الحل:**
1. **submit_nonce:** يُؤخذ `cs_main` لفترة وجيزة مرتين، ولا يُحتجز أبداً أثناء التحقق من الإثبات
   - `GetNewBlockContext()` يتعامل مع القفل داخلياً
   - استحواذ قصير ثانٍ للبحث عن التعيين
   - كل التحقق قبل إرسال الصائغ

2. **الصائغ:** بنية قائمة على الطابور
   - خيط عامل واحد (يُضمّ عند الإيقاف)
   - سياق جديد عند كل وصول
   - `cs_main` يُؤخذ فقط لعمليات بحث قصيرة عن رأس السلسلة، وليس أبداً أثناء احتجاز `cs_wallet`

3. **فحوصات المحفظة:** تُنفذ قبل العمليات المكلفة
   - رفض مبكر إذا لم يتوفر مفتاح
   - منفصلة عن وصول حالة سلسلة الكتل

### تحسينات الأداء

**التحقق بالفشل السريع:**
```
1. فحوصات الصيغة (فورية)
2. التحقق من السياق (خفيف)
3. التحقق من المحفظة (محلي)
4. التحقق من الإثبات (SIMD مكلف)
```

**جلب سياق واحد:**
- استدعاء `GetNewBlockContext()` واحد لكل إرسال
- تخزين النتائج مؤقتاً لفحوصات متعددة
- استحواذ قصير إضافي واحد على cs_main (البحث عن التعيين في RPC، ووقت رأس السلسلة في الصائغ)

**كفاءة الطابور:**
- هيكل إرسال خفيف
- لا base_target/deadline في الطابور (يُعاد حسابها حديثاً)
- بصمة ذاكرة دنيا

### معالجة القِدم

**تصميم صائغ "بسيط":**
- لا اشتراكات في أحداث واجهة التحقق (نقطة الربط الوحيدة هي رد نداء الصياغة الدفاعية المُستدعى من التحقق من رأس الكتلة)
- تحقق كسول عند الحاجة
- تجاهل صامت للإرسالات القديمة

**الفوائد:**
- بنية بسيطة
- لا مزامنة معقدة
- متين ضد الحالات الحافة

**الحالات الحافة المُعالجة:**
- تغييرات تجزئة رأس السلسلة (كتلة جديدة، ارتفاع جديد، توقيع توليد جديد) → تجاهل
- تغييرات الهدف الأساسي → إعادة حساب الموعد النهائي
- إعادة التنظيم → إعادة تعيين حالة الصياغة

### التفاصيل التشفيرية

**توقيع التوليد:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**تجزئة توقيع الكتلة:**
```cpp
// يستخدم HashWriter (double-SHA256) مع تسلسل Bitcoin (سلاسل مسبوقة بطولها)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // double-SHA256
```

**صيغة التوقيع المضغوط:**
- 65 بايت: [recovery_id][r][s]
- يسمح باسترداد المفتاح العام
- يُستخدم لكفاءة المساحة

**معرف الحساب:**
- HASH160 20 بايت للمفتاح العام المضغوط
- نفس تجزئة المفتاح ذات 20 بايت المستخدمة كبرنامج witness في P2WPKH؛ PoCX يقبل عناوين P2WPKH (bech32) فقط

### القيود المعروفة

1. لا مقاييس أداء (معدلات الإرسال، توزيعات المواعيد النهائية)
2. لا تصنيف مفصل للأخطاء للمُعدّنين
3. استعلام محدود لحالة الصائغ (الموعد النهائي الحالي، عمق الطابور)

---

## مراجع الكود

**التنفيذات الأساسية:**
- واجهة RPC: `src/pocx/rpc/mining.cpp`
- طابور الصائغ: `src/pocx/mining/scheduler.cpp`
- التحقق من الإثبات: `src/pocx/consensus/proof.cpp`
- التحقق من التوقيع: `src/pocx/consensus/signature.cpp`
- ثني الوقت: `src/pocx/algorithms/time_bending.cpp`
- التحقق من الكتلة: `src/validation.cpp` (CheckBlockHeader، ConnectBlock)
- منطق التعيين: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- إدارة السياق: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**هياكل البيانات:**
- صيغة الكتلة: `src/primitives/block.h`
- معلمات الإجماع: `src/consensus/params.h`
- تتبع التعيين: `src/coins.h` (ملحقات CCoinsViewCache)

---

## الملحق: مواصفات الخوارزميات

### صيغة ثني الوقت

**التعريف الرياضي:**
```
raw_deadline = quality / base_target  (خام)

time_bended_deadline = scale * (raw_deadline)^(1/3)

حيث:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**التنفيذ:**
- حساب نقطة ثابتة (صيغة Q42)
- حساب الجذر التكعيبي بأعداد صحيحة فقط
- محسّن لحساب 256-bit

### حساب الجودة

**العملية:**
1. اشتقاق فهرس scoop (0–4095) من توقيع التوليد والارتفاع
2. الحصول على ذلك الـ scoop من nonce عند مستوى التحجيم المُدّعى: المُعدّن يقرؤه من الرسم، والمُحقق يعيد توليده (XOR لعدد 2^level من nonces الأساسية)
3. التجزئة: `Shabal256Lite(scoop_data, generation_signature)`
4. النتيجة هي الجودة (الأقل أفضل)

**التحجيم:**
- المستوى X0: خط أساس POC2 (نظري)
- المستوى X1: خط أساس XOR-transpose
- المستوى Xn: 2^(n-1) × عمل X1 مضمّن
- تحجيم أعلى = عمل توليد رسم أكثر

### تعديل الهدف الأساسي

**تعديل كل كتلة:**
1. حساب المتوسط المتحرك للأهداف الأساسية الأخيرة
2. حساب الفترة الفعلية مقابل الفترة المستهدفة لنافذة متدحرجة
3. تعديل الهدف الأساسي بالتناسب
4. التحديد لمنع التقلبات الشديدة

**الصيغة:**
```
avg_base_target = moving_average(الأهداف الأساسية الأخيرة)

// تصحيح هجين: وقت الساعة الفعلي مُعدَّلاً بالمواعيد النهائية المثنية
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target لكل كتلة في النافذة (موعدها النهائي الخام غير المثني)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // ليس أسهل من كتلة التكوين أبداً
new_base_target = max(new_base_target, 1)
```

الكتلة التي تلي كتلة التكوين تستخدم الهدف الأساسي لكتلة التكوين دون تغيير.

---

*يعكس هذا التوثيق تنفيذ إجماع PoCX اعتباراً من v31.3.1-pocx (ديسمبر 2026).*

---

[→ السابق: صيغة الرسم](2-plot-format.md) | [📘 جدول المحتويات](index.md) | [التالي: تعيينات الصياغة →](4-forging-assignments.md)
