# مكتبة qwix للغة APL

مكتبة qwix للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `qwix`.

## التثبيت

```
عمار مكتبة تحميل qwix
```

أو من داخل مشروعك:

```apl
استورد qwix
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `qwix`، فلازم تكون متسطبة:

```
pip install qwix
```

## الكلمات اللي بتضيفها

**181 عنصراً عربياً** (الدوال: 165، الثوابت: 16).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `قويكس_كونتريب_اوق_اوق_رول` | `qwix.contrib.awq.AwqRule` | دالة |
| `قويكس_كونتريب_اوق_اوق_كاليبراتيون_بروفيدير` | `qwix.contrib.awq.AwqCalibrationProvider` | دالة |
| `قويكس_كونتريب_اوق_اوق_كاليبراتيون_بروفيدير_جلب_إحصاءات_سوفيكس` | `qwix.contrib.awq.AwqCalibrationProvider.get_stats_suffix` | دالة |
| `قويكس_كونتريب_اوق_اوق_كاليبراتيون_بروفيدير_جلب_رول_نوع` | `qwix.contrib.awq.AwqCalibrationProvider.get_rule_type` | دالة |
| `قويكس_كونتريب_اوق_اوق_كاليبراتيون_بروفيدير_كومبوت_إحصاءات` | `qwix.contrib.awq.AwqCalibrationProvider.compute_stats` | دالة |
| `قويكس_كونتريب_اوق_اوق_ينفيرينك_بروفيدير` | `qwix.contrib.awq.AwqInferenceProvider` | دالة |
| `قويكس_كونتريب_اوق_اوق_ينفيرينك_بروفيدير_جلب_ينتيرسيبت_طبّق` | `qwix.contrib.awq.AwqInferenceProvider.get_intercept_map` | دالة |
| `قويكس_كونتريب_اوق_اوق_ينفيرينك_بروفيدير_دوت_جينيرال` | `qwix.contrib.awq.AwqInferenceProvider.dot_general` | دالة |
| `قويكس_كونتريب_اوق_اوق_ينفيرينك_بروفيدير_ينسوم` | `qwix.contrib.awq.AwqInferenceProvider.einsum` | دالة |
| `قويكس_كونتريب_اوق_كوانتيز_بارامس` | `qwix.contrib.awq.quantize_params` | دالة |
| `قويكس_كونتريب_اوق_كور_سيرتش_وبتيمال_سكاليس` | `qwix.contrib.awq_core.search_optimal_scales` | دالة |
| `قويكس_كونتريب_اوق_كور_كوانتيز_ويغت` | `qwix.contrib.awq_core.quantize_weight` | دالة |
| `قويكس_كونتريب_اوق_كور_كومبوت_اكت_سكال` | `qwix.contrib.awq_core.compute_act_scale` | دالة |
| `قويكس_كونتريب_اوق_ويث_اوق_سكال` | `qwix.contrib.awq.WithAwqScale` | دالة |
| `قويكس_كونتريب_اوق_ويث_اوق_سكال_ريبلاك` | `qwix.contrib.awq.WithAwqScale.replace` | دالة |
| `قويكس_كونتريب_باديد_بتق_إنشاء_كوانتيزيد_بارام` | `qwix.contrib.padded_ptq.create_quantized_param` | دالة |
| `قويكس_كونتريب_باديد_بتق_باديد_Q_اري` | `qwix.contrib.padded_ptq.PaddedQArray` | دالة |
| `قويكس_كونتريب_باديد_بتق_باديد_Q_اري_ريبلاك` | `qwix.contrib.padded_ptq.PaddedQArray.replace` | دالة |
| `قويكس_كونتريب_باديد_بتق_جلب_باديد_شاب` | `qwix.contrib.padded_ptq.get_padded_shape` | دالة |
| `قويكس_كونتريب_باديد_بتق_حشو_إلى_شاب` | `qwix.contrib.padded_ptq.pad_to_shape` | دالة |
| `قويكس_كونتريب_باديد_بتق_دوت_جينيرال` | `qwix.contrib.padded_ptq.dot_general` | دالة |
| `قويكس_كونتريب_باديد_بتق_ديكوانتيز` | `qwix.contrib.padded_ptq.dequantize` | دالة |
| `قويكس_كونتريب_باديد_بتق_كوانتيز` | `qwix.contrib.padded_ptq.quantize` | دالة |
| `قويكس_كونتريب_باديد_بتق_كوانتيز_اكت` | `qwix.contrib.padded_ptq.quantize_act` | دالة |
| `قويكس_كونتريب_باديد_بتق_كوانتيز_بارامس` | `qwix.contrib.padded_ptq.quantize_params` | دالة |
| `قويكس_كونتريب_باديد_بتق_ينسوم` | `qwix.contrib.padded_ptq.einsum` | دالة |
| `قويكس_كونتريب_جبتق_جبتق_رول` | `qwix.contrib.gptq.GptqRule` | دالة |
| `قويكس_كونتريب_جبتق_جبتق_كاليبراتيون_بروفيدير` | `qwix.contrib.gptq.GptqCalibrationProvider` | دالة |
| `قويكس_كونتريب_جبتق_جبتق_كاليبراتيون_بروفيدير_جلب_إحصاءات_سوفيكس` | `qwix.contrib.gptq.GptqCalibrationProvider.get_stats_suffix` | دالة |
| `قويكس_كونتريب_جبتق_جبتق_كاليبراتيون_بروفيدير_جلب_رول_نوع` | `qwix.contrib.gptq.GptqCalibrationProvider.get_rule_type` | دالة |
| `قويكس_كونتريب_جبتق_جبتق_كاليبراتيون_بروفيدير_كومبوت_إحصاءات` | `qwix.contrib.gptq.GptqCalibrationProvider.compute_stats` | دالة |
| `قويكس_كونتريب_جبتق_كوانتيز_بارامس` | `qwix.contrib.gptq.quantize_params` | دالة |
| `قويكس_كونتريب_جبتق_كور_تشوليسكي_ينفيرس` | `qwix.contrib.gptq_core.cholesky_inverse` | دالة |
| `قويكس_كونتريب_جبتق_كور_جد_بارامس` | `qwix.contrib.gptq_core.find_params` | دالة |
| `قويكس_كونتريب_جبتق_كور_كوانتيز` | `qwix.contrib.gptq_core.quantize` | دالة |
| `قويكس_كونتريب_جبتق_كور_كوانتيز_ويغت` | `qwix.contrib.gptq_core.quantize_weight` | دالة |
| `قويكس_كونتريب_جبتق_كور_كومبوت_هيسيان` | `qwix.contrib.gptq_core.compute_hessian` | دالة |
| `قويكس_كونتريب_سموث_كوانت_سق_رول` | `qwix.contrib.smooth_quant.SqRule` | دالة |
| `قويكس_كونتريب_سموث_كوانت_سق_كاليبراتيون_بروفيدير` | `qwix.contrib.smooth_quant.SqCalibrationProvider` | دالة |
| `قويكس_كونتريب_سموث_كوانت_سق_كاليبراتيون_بروفيدير_جلب_إحصاءات_سوفيكس` | `qwix.contrib.smooth_quant.SqCalibrationProvider.get_stats_suffix` | دالة |
| `قويكس_كونتريب_سموث_كوانت_سق_كاليبراتيون_بروفيدير_جلب_رول_نوع` | `qwix.contrib.smooth_quant.SqCalibrationProvider.get_rule_type` | دالة |
| `قويكس_كونتريب_سموث_كوانت_سق_كاليبراتيون_بروفيدير_كومبوت_إحصاءات` | `qwix.contrib.smooth_quant.SqCalibrationProvider.compute_stats` | دالة |
| `قويكس_كونتريب_سموث_كوانت_سق_ينفيرينك_بروفيدير` | `qwix.contrib.smooth_quant.SqInferenceProvider` | دالة |
| `قويكس_كونتريب_سموث_كوانت_سق_ينفيرينك_بروفيدير_جلب_ينتيرسيبت_طبّق` | `qwix.contrib.smooth_quant.SqInferenceProvider.get_intercept_map` | دالة |
| `قويكس_كونتريب_سموث_كوانت_سق_ينفيرينك_بروفيدير_دوت_جينيرال` | `qwix.contrib.smooth_quant.SqInferenceProvider.dot_general` | دالة |
| `قويكس_كونتريب_سموث_كوانت_كوانتيز_بارامس` | `qwix.contrib.smooth_quant.quantize_params` | دالة |
| `قويكس_كونتريب_سموث_كوانت_كومبوت_سكاليس_راتيو` | `qwix.contrib.smooth_quant.compute_scales_ratio` | دالة |
| `قويكس_كونتريب_سموث_كوانت_ويث_سق_سكال` | `qwix.contrib.smooth_quant.WithSqScale` | دالة |
| `قويكس_كونتريب_سموث_كوانت_ويث_سق_سكال_ريبلاك` | `qwix.contrib.smooth_quant.WithSqScale.replace` | دالة |
| `قويكس_كونتريب_قيب_قيب_رول` | `qwix.contrib.qep.QepRule` | دالة |
| `قويكس_كونتريب_قيب_قيب_ستاج` | `qwix.contrib.qep.QepStage` | دالة |
| `قويكس_كونتريب_قيب_قيب_نتيجة` | `qwix.contrib.qep.QepResult` | دالة |
| `قويكس_كونتريب_قيب_كوانتيز` | `qwix.contrib.qep.quantize` | دالة |
| `قويكس_كونتريب_قيب_كوانتيز_بارامس` | `qwix.contrib.qep.quantize_params` | دالة |
| `قويكس_كونتريب_قيب_كور_كومبوت_قيب_إحصاءات` | `qwix.contrib.qep_core.compute_qep_stats` | دالة |
| `قويكس_كونتريب_قيب_كور_ويغت_كوريكت` | `qwix.contrib.qep_core.weight_correct` | دالة |
| `قويكس_كونتريب_كاليبراتيون_سينجل_باس_كاليبراتيون_بروفيدير` | `qwix.contrib.calibration.SinglePassCalibrationProvider` | دالة |
| `قويكس_كونتريب_كاليبراتيون_سينجل_باس_كاليبراتيون_بروفيدير_كومبوت_إحصاءات` | `qwix.contrib.calibration.SinglePassCalibrationProvider.compute_stats` | دالة |
| `قويكس_كونتريب_كاليبراتيون_كاليبراتيد_كوانت_كونتيكست` | `qwix.contrib.calibration.CalibratedQuantContext` | دالة |
| `قويكس_كونتريب_كاليبراتيون_كاليبراتيون_بروفيدير` | `qwix.contrib.calibration.CalibrationProvider` | دالة |
| `قويكس_كونتريب_كاليبراتيون_كاليبراتيون_بروفيدير_جلب_إحصاءات_سوفيكس` | `qwix.contrib.calibration.CalibrationProvider.get_stats_suffix` | دالة |
| `قويكس_كونتريب_كاليبراتيون_كاليبراتيون_بروفيدير_جلب_رول_نوع` | `qwix.contrib.calibration.CalibrationProvider.get_rule_type` | دالة |
| `قويكس_كونتريب_كاليبراتيون_كاليبراتيون_بروفيدير_جلب_ينتيرسيبت_طبّق` | `qwix.contrib.calibration.CalibrationProvider.get_intercept_map` | دالة |
| `قويكس_كونتريب_كاليبراتيون_كاليبراتيون_بروفيدير_دوت_جينيرال` | `qwix.contrib.calibration.CalibrationProvider.dot_general` | دالة |
| `قويكس_كونتريب_كاليبراتيون_كاليبراتيون_بروفيدير_ينسوم` | `qwix.contrib.calibration.CalibrationProvider.einsum` | دالة |
| `قويكس_كونتريب_كاليبراتيون_كوانتيز_بارامس_ويث_كاليبراتيون` | `qwix.contrib.calibration.quantize_params_with_calibration` | دالة |
| `قويكس_كونتريب_كاليبراتيون_نورماليز_ويغت` | `qwix.contrib.calibration.normalize_weight` | دالة |
| `قويكس_كونتريب_كاليبراتيون_يكستراكت_كاليبراتيد_كوانت_كونتيكست` | `qwix.contrib.calibration.extract_calibrated_quant_context` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_ريفيرينك_ضرب_مصفوفات` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.reference_matmul` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_ريلاتيف_خطأ` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.relative_error` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_عشوائي_ينبوتس` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.random_inputs` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_ف_32_ضرب_مصفوفات` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.f32_matmul` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_اسيرت_أغلق_إلى_ريفيرينك` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.assert_close_to_reference` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_أغلق_إلى_ف_32_ضرب_مصفوفات_0` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_close_to_f32_matmul0` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_أغلق_إلى_ف_32_ضرب_مصفوفات_1` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_close_to_f32_matmul1` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_أغلق_إلى_ف_32_ضرب_مصفوفات_2` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_close_to_f32_matmul2` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_أغلق_إلى_ف_32_ضرب_مصفوفات_3` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_close_to_f32_matmul3` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_أغلق_إلى_ف_32_ضرب_مصفوفات_4` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_close_to_f32_matmul4` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_أغلق_إلى_ف_32_ضرب_مصفوفات_5` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_close_to_f32_matmul5` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_أغلق_إلى_ف_32_ضرب_مصفوفات_6` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_close_to_f32_matmul6` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_جراد_مطابقات_ريفيرينك` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_grad_matches_reference` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_جراد_ويث_قاري_رهس` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_grad_with_qarray_rhs` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_جراد_ويث_ميكسيد_دتيبيس` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_grad_with_mixed_dtypes` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_ريجيكتس_باد_ينبوتس` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_rejects_bad_inputs` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_قاري_رهس_مطابقات_بلين_رهس` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_qarray_rhs_matches_plain_rhs` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_مطابقات_ريفيرينك_0` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_matches_reference0` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_مطابقات_ريفيرينك_1` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_matches_reference1` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_مطابقات_ريفيرينك_10` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_matches_reference10` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_مطابقات_ريفيرينك_11` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_matches_reference11` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_مطابقات_ريفيرينك_12` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_matches_reference12` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_مطابقات_ريفيرينك_13` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_matches_reference13` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_مطابقات_ريفيرينك_2` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_matches_reference2` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_مطابقات_ريفيرينك_3` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_matches_reference3` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_مطابقات_ريفيرينك_4` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_matches_reference4` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_مطابقات_ريفيرينك_5` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_matches_reference5` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_مطابقات_ريفيرينك_6` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_matches_reference6` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_مطابقات_ريفيرينك_7` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_matches_reference7` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_مطابقات_ريفيرينك_8` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_matches_reference8` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_أساس_تيست_مطابقات_ريفيرينك_9` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FusedFp8MatmulTestBase.test_matches_reference9` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_كوانتيز_بير_كولومن` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.quantize_per_column` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_درهس_كيرنيل_جلب_درهس_هيوريستيكس_إعداد` | `qwix.contrib.kernels.fused_fp8_matmul.drhs_kernel.get_drhs_heuristics_config` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_درهس_كيرنيل_فوسيد_فب_8_درهس_بالاس` | `qwix.contrib.kernels.fused_fp8_matmul.drhs_kernel.fused_fp8_drhs_pallas` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_درهس_كيرنيل_فيت_درهس_تيليس` | `qwix.contrib.kernels.fused_fp8_matmul.drhs_kernel.fit_drhs_tiles` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_دلهس_كيرنيل_جلب_دلهس_هيوريستيكس_إعداد` | `qwix.contrib.kernels.fused_fp8_matmul.dlhs_kernel.get_dlhs_heuristics_config` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_دلهس_كيرنيل_دلهس_فميم_بايتات` | `qwix.contrib.kernels.fused_fp8_matmul.dlhs_kernel.dlhs_vmem_bytes` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_دلهس_كيرنيل_فوسيد_فب_8_دلهس_بالاس` | `qwix.contrib.kernels.fused_fp8_matmul.dlhs_kernel.fused_fp8_dlhs_pallas` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_دلهس_كيرنيل_فيت_دلهس_تيليس` | `qwix.contrib.kernels.fused_fp8_matmul.dlhs_kernel.fit_dlhs_tiles` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_ريفيرينك_رهس_اس_فب_8` | `qwix.contrib.kernels.fused_fp8_matmul.reference.rhs_as_fp8` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_ريفيرينك_فاليدات_وبيراندس` | `qwix.contrib.kernels.fused_fp8_matmul.reference.validate_operands` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_ريفيرينك_فوسيد_فب_8_درهس_ريفيرينك` | `qwix.contrib.kernels.fused_fp8_matmul.reference.fused_fp8_drhs_reference` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_ريفيرينك_فوسيد_فب_8_دلهس_ريفيرينك` | `qwix.contrib.kernels.fused_fp8_matmul.reference.fused_fp8_dlhs_reference` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_ريفيرينك_فوسيد_فب_8_ضرب_مصفوفات_ريفيرينك` | `qwix.contrib.kernels.fused_fp8_matmul.reference.fused_fp8_matmul_reference` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_ريفيرينك_فوسيد_فب_8_ضرب_مصفوفات_فجب_ريفيرينك` | `qwix.contrib.kernels.fused_fp8_matmul.reference.fused_fp8_matmul_vjp_reference` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_ريفيرينك_كوانتيز_روس_فب_8` | `qwix.contrib.kernels.fused_fp8_matmul.reference.quantize_rows_fp8` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_ريفيرينك_كوانتيز_كولس_فب_8` | `qwix.contrib.kernels.fused_fp8_matmul.reference.quantize_cols_fp8` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_فوروارد_كيرنيل_إعداد` | `qwix.contrib.kernels.fused_fp8_matmul.forward_kernel.Config` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_فوروارد_كيرنيل_افتراضي_بلوك_ك` | `qwix.contrib.kernels.fused_fp8_matmul.forward_kernel.default_block_k` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_فوروارد_كيرنيل_بيك_تيل` | `qwix.contrib.kernels.fused_fp8_matmul.forward_kernel.pick_tile` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_فوروارد_كيرنيل_تيل_كانديداتيس` | `qwix.contrib.kernels.fused_fp8_matmul.forward_kernel.tile_candidates` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_فوروارد_كيرنيل_جلب_هيوريستيكس_إعداد` | `qwix.contrib.kernels.fused_fp8_matmul.forward_kernel.get_heuristics_config` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_فوروارد_كيرنيل_فب_8_ضرب_مصفوفات_سوبورتيد_عند` | `qwix.contrib.kernels.fused_fp8_matmul.forward_kernel.fp8_matmul_supported_on` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_فوروارد_كيرنيل_فوروارد_فميم_بايتات` | `qwix.contrib.kernels.fused_fp8_matmul.forward_kernel.forward_vmem_bytes` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_فوروارد_كيرنيل_فوسيد_فب_8_ضرب_مصفوفات_بالاس` | `qwix.contrib.kernels.fused_fp8_matmul.forward_kernel.fused_fp8_matmul_pallas` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_فوروارد_كيرنيل_فيت_فوروارد_تيليس` | `qwix.contrib.kernels.fused_fp8_matmul.forward_kernel.fit_forward_tiles` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_وب_فوسيد_فب_8_ضرب_مصفوفات` | `qwix.contrib.kernels.fused_fp8_matmul.op.fused_fp8_matmul` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_هادامارد_كوانتيز_فوسيد_هادامارد_كوانتيز` | `qwix.contrib.kernels.fused_hadamard_quantize.fused_hadamard_quantize` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_هادامارد_كوانتيز_فوسيد_هادامارد_كوانتيز_كيرنيل` | `qwix.contrib.kernels.fused_hadamard_quantize.fused_hadamard_quantize_kernel` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_هادامارد_كوانتيز_كوانتيز_ا_تيل` | `qwix.contrib.kernels.fused_hadamard_quantize.quantize_a_tile` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_هادامارد_كوانتيزيد_ضرب_مصفوفات_كوانتيز_ا_تيل` | `qwix.contrib.kernels.fused_hadamard_quantized_matmul.quantize_a_tile` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_هادامارد_كوانتيزيد_ضرب_مصفوفات_هادامارد_ترانسفورم_رهس` | `qwix.contrib.kernels.fused_hadamard_quantized_matmul.hadamard_transform_rhs` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_هادامارد_كوانتيزيد_ضرب_مصفوفات_هادامارد_كوانتيز_مولتيبلي` | `qwix.contrib.kernels.fused_hadamard_quantized_matmul.hadamard_quantize_multiply` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_هادامارد_كوانتيزيد_ضرب_مصفوفات_هادامارد_كوانتيز_مولتيبلي_كيرنيل` | `qwix.contrib.kernels.fused_hadamard_quantized_matmul.hadamard_quantize_multiply_kernel` | دالة |
| `قويكس_كونتريب_كيرنيلس_فوسيد_هادامارد_كوانتيزيد_ضرب_مصفوفات_هادامارد_ماتريكس` | `qwix.contrib.kernels.fused_hadamard_quantized_matmul.hadamard_matrix` | دالة |
| `قويكس_كونتريب_كيرنيلس_كوانتيزيد_ضرب_مصفوفات_كان_وس_قم` | `qwix.contrib.kernels.quantized_matmul.can_use_qmm` | دالة |
| `قويكس_كونتريب_كيرنيلس_كوانتيزيد_ضرب_مصفوفات_كان_وس_قم_ين_دوت_جينيرال` | `qwix.contrib.kernels.quantized_matmul.can_use_qmm_in_dot_general` | دالة |
| `قويكس_كونتريب_كيرنيلس_كوانتيزيد_ضرب_مصفوفات_كوانتيزيد_ضرب_مصفوفات` | `qwix.contrib.kernels.quantized_matmul.quantized_matmul` | دالة |
| `قويكس_كونتريب_كيرنيلس_كوانتيزيد_ضرب_مصفوفات_كوانتيزيد_ضرب_مصفوفات_إعداد` | `qwix.contrib.kernels.quantized_matmul.QuantizedMatmulConfig` | دالة |
| `قويكس_كونتريب_كيرنيلس_كوانتيزيد_ضرب_مصفوفات_كوانتيزيد_ضرب_مصفوفات_كيرنيل` | `qwix.contrib.kernels.quantized_matmul.quantized_matmul_kernel` | دالة |
| `قويكس_كونتريب_كيرنيلس_لهس_فوسيد_كوانتيزيد_ضرب_مصفوفات_كوانتيز_ا_تيل` | `qwix.contrib.kernels.lhs_fused_quantized_matmul.quantize_a_tile` | دالة |
| `قويكس_كونتريب_كيرنيلس_لهس_فوسيد_كوانتيزيد_ضرب_مصفوفات_لهس_فوسيد_قم_كيرنيل` | `qwix.contrib.kernels.lhs_fused_quantized_matmul.lhs_fused_qmm_kernel` | دالة |
| `قويكس_كونتريب_كيرنيلس_لهس_فوسيد_كوانتيزيد_ضرب_مصفوفات_لهس_فوسيد_كوانتيزيد_ضرب_مصفوفات` | `qwix.contrib.kernels.lhs_fused_quantized_matmul.lhs_fused_quantized_matmul` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_ريفيرينك_بالي_هادامارد` | `qwix.contrib.kernels.hadamard.reference.paley_hadamard` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_ريفيرينك_سكال_فروم_ابسماكس_ف_32` | `qwix.contrib.kernels.hadamard.reference.scale_from_absmax_f32` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_ريفيرينك_عشوائي_سيجنس` | `qwix.contrib.kernels.hadamard.reference.random_signs` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_ريفيرينك_فاليدات_هادامارد_ارجس` | `qwix.contrib.kernels.hadamard.reference.validate_hadamard_args` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_ريفيرينك_كوانتيز_روس_2_د` | `qwix.contrib.kernels.hadamard.reference.quantize_rows_2d` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_ريفيرينك_كوانتيز_ويث_سكال_2_د` | `qwix.contrib.kernels.hadamard.reference.quantize_with_scale_2d` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_ريفيرينك_نورماليز_قتيب` | `qwix.contrib.kernels.hadamard.reference.normalize_qtype` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_ريفيرينك_هادامارد_دوّر_ريفيرينك` | `qwix.contrib.kernels.hadamard.reference.hadamard_rotate_reference` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_ريفيرينك_هادامارد_دوّر_كوانتيز_ريفيرينك` | `qwix.contrib.kernels.hadamard.reference.hadamard_rotate_quantize_reference` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_ريفيرينك_هادامارد_فاكتورس` | `qwix.contrib.kernels.hadamard.reference.hadamard_factors` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_ريفيرينك_هل_سوبورتيد_قتيب` | `qwix.contrib.kernels.hadamard.reference.is_supported_qtype` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_كيرنيل_إعداد` | `qwix.contrib.kernels.hadamard.kernel.Config` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_كيرنيل_افتراضي_فميم_حد_بايتات` | `qwix.contrib.kernels.hadamard.kernel.default_vmem_limit_bytes` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_كيرنيل_جلب_هيوريستيكس_إعداد` | `qwix.contrib.kernels.hadamard.kernel.get_heuristics_config` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_كيرنيل_ديفيسورس_اليجنيد` | `qwix.contrib.kernels.hadamard.kernel.divisors_aligned` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_كيرنيل_فاليدات_بالاس_إعداد` | `qwix.contrib.kernels.hadamard.kernel.validate_pallas_config` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_كيرنيل_هادامارد_بالاس_2_د` | `qwix.contrib.kernels.hadamard.kernel.hadamard_pallas_2d` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_كيرنيل_هادامارد_بالاس_سوبورتيد` | `qwix.contrib.kernels.hadamard.kernel.hadamard_pallas_supported` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_كيرنيل_هادامارد_فميم_بايتات` | `qwix.contrib.kernels.hadamard.kernel.hadamard_vmem_bytes` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_وب_هادامارد_دوت_جينيرال_قت` | `qwix.contrib.kernels.hadamard.op.hadamard_dot_general_qt` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_وب_هادامارد_دوّر` | `qwix.contrib.kernels.hadamard.op.hadamard_rotate` | دالة |
| `قويكس_كونتريب_كيرنيلس_هادامارد_وب_هادامارد_دوّر_كوانتيز` | `qwix.contrib.kernels.hadamard.op.hadamard_rotate_quantize` | دالة |
| `قويكس_كونتريب_هادامارد_روت_هادامارد_دوّر_ينبوتس` | `qwix.contrib.hadamard_rot.hadamard_rotate_inputs` | دالة |
| `قويكس_كونتريب_باديد_بتق_قاري_KEEP_باديد_SHAPE` | `qwix.contrib.padded_ptq.QARRAY_KEEP_PADDED_SHAPE` | ثابت |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_FP8_NOISE_TOL` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FP8_NOISE_TOL` | ثابت |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_FP8_ريكونستروكتيون_RTOL` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.FP8_RECONSTRUCTION_RTOL` | ثابت |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_تيست_وتيلس_SAME_كوانتيزاتيون_TOL` | `qwix.contrib.kernels.fused_fp8_matmul.test_utils.SAME_QUANTIZATION_TOL` | ثابت |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_دلهس_كيرنيل_VMEM_بودجيت_BYTES` | `qwix.contrib.kernels.fused_fp8_matmul.dlhs_kernel.VMEM_BUDGET_BYTES` | ثابت |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_ريفيرينك_FP8_MAX` | `qwix.contrib.kernels.fused_fp8_matmul.reference.FP8_MAX` | ثابت |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_فوروارد_كيرنيل_BLOCK_اليجنمينت` | `qwix.contrib.kernels.fused_fp8_matmul.forward_kernel.BLOCK_ALIGNMENT` | ثابت |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_فوروارد_كيرنيل_SX_LANES` | `qwix.contrib.kernels.fused_fp8_matmul.forward_kernel.SX_LANES` | ثابت |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_فوروارد_كيرنيل_VMEM_LIMIT_BYTES` | `qwix.contrib.kernels.fused_fp8_matmul.forward_kernel.VMEM_LIMIT_BYTES` | ثابت |
| `قويكس_كونتريب_كيرنيلس_فوسيد_فب_8_ضرب_مصفوفات_فوروارد_كيرنيل_VMEM_بودجيت_BYTES` | `qwix.contrib.kernels.fused_fp8_matmul.forward_kernel.VMEM_BUDGET_BYTES` | ثابت |
| `قويكس_كونتريب_كيرنيلس_فوسيد_هادامارد_كوانتيزيد_ضرب_مصفوفات_HAD_LHS_KEY_FOLD_IN` | `qwix.contrib.kernels.fused_hadamard_quantized_matmul.HAD_LHS_KEY_FOLD_IN` | ثابت |
| `قويكس_كونتريب_كيرنيلس_فوسيد_هادامارد_كوانتيزيد_ضرب_مصفوفات_HAD_RHS_KEY_FOLD_IN` | `qwix.contrib.kernels.fused_hadamard_quantized_matmul.HAD_RHS_KEY_FOLD_IN` | ثابت |
| `قويكس_كونتريب_كيرنيلس_هادامارد_كيرنيل_BLOCK_اليجنمينت` | `qwix.contrib.kernels.hadamard.kernel.BLOCK_ALIGNMENT` | ثابت |
| `قويكس_كونتريب_كيرنيلس_هادامارد_كيرنيل_SX_LANES` | `qwix.contrib.kernels.hadamard.kernel.SX_LANES` | ثابت |
| `قويكس_كونتريب_كيرنيلس_هادامارد_كيرنيل_VMEM_بودجيت_فراكتيون` | `qwix.contrib.kernels.hadamard.kernel.VMEM_BUDGET_FRACTION` | ثابت |
| `قويكس_كونتريب_كيرنيلس_هادامارد_كيرنيل_افتراضي_VMEM_LIMIT_BYTES` | `qwix.contrib.kernels.hadamard.kernel.DEFAULT_VMEM_LIMIT_BYTES` | ثابت |
