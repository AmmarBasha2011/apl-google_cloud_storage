# مكتبة google_cloud_storage للغة APL

تخزين جوجل السحابي. كلمات عربية للغة APL تلف حزمة Python الحقيقية `google.cloud.storage`.

## التثبيت

```
عمار مكتبة تحميل google_cloud_storage
```

أو من داخل مشروعك:

```apl
استورد google.cloud.storage
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `google.cloud.storage`، فلازم تكون متسطبة:

```
pip install google-cloud-storage
```

## الكلمات اللي بتضيفها

**261 عنصراً عربياً** (الدوال: 186، الثوابت: 75).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `جوجل_ستورج_كلاود_ستوراج_إعادة_محاولة_كونديتيونال_إعادة_محاولة_بوليسي` | `google.cloud.storage.retry.ConditionalRetryPolicy` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_إعادة_محاولة_كونديتيونال_إعادة_محاولة_بوليسي_جلب_إعادة_محاولة_بوليسي_يف_كونديتيونس_ميت` | `google.cloud.storage.retry.ConditionalRetryPolicy.get_retry_policy_if_conditions_met` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_إعادة_محاولة_يس_جينيراتيون_سبيسيفيد` | `google.cloud.storage.retry.is_generation_specified` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_إعادة_محاولة_يس_ميتاجينيراتيون_سبيسيفيد` | `google.cloud.storage.retry.is_metageneration_specified` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_إعادة_محاولة_يس_يتاج_ين_بيانات` | `google.cloud.storage.retry.is_etag_in_data` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_إعادة_محاولة_يس_يتاج_ين_جسون` | `google.cloud.storage.retry.is_etag_in_json` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_ACL` | `google.cloud.storage.acl.ACL` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_ACL_أضف_ينتيتي` | `google.cloud.storage.acl.ACL.add_entity` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_ACL_امسح` | `google.cloud.storage.acl.ACL.clear` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_ACL_جلب_ينتيتي` | `google.cloud.storage.acl.ACL.get_entity` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_ACL_جلب_ينتيتيس` | `google.cloud.storage.acl.ACL.get_entities` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_ACL_جمّع` | `google.cloud.storage.acl.ACL.group` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_ACL_دومين` | `google.cloud.storage.acl.ACL.domain` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_ACL_ريسيت` | `google.cloud.storage.acl.ACL.reset` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_ACL_ريلود` | `google.cloud.storage.acl.ACL.reload` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_ACL_ساف` | `google.cloud.storage.acl.ACL.save` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_ACL_ساف_بريديفينيد` | `google.cloud.storage.acl.ACL.save_predefined` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_ACL_فاليدات_بريديفينيد` | `google.cloud.storage.acl.ACL.validate_predefined` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_ACL_كل` | `google.cloud.storage.acl.ACL.all` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_ACL_كل_اوثينتيكاتيد` | `google.cloud.storage.acl.ACL.all_authenticated` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_ACL_وسير` | `google.cloud.storage.acl.ACL.user` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_ACL_يملك_ينتيتي` | `google.cloud.storage.acl.ACL.has_entity` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_ACL_ينتيتي` | `google.cloud.storage.acl.ACL.entity` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_ACL_ينتيتي_فروم_قاموس` | `google.cloud.storage.acl.ACL.entity_from_dict` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_افتراضي_وبجيكت_ACL` | `google.cloud.storage.acl.DefaultObjectACL` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_بوكيت_ACL` | `google.cloud.storage.acl.BucketACL` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_وبجيكت_ACL` | `google.cloud.storage.acl.ObjectACL` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_وبجيكت_ACL_امسح` | `google.cloud.storage.acl.ObjectACL.clear` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_وبجيكت_ACL_ساف` | `google.cloud.storage.acl.ObjectACL.save` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_اكل_وبجيكت_ACL_ساف_بريديفينيد` | `google.cloud.storage.acl.ObjectACL.save_predefined` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_باتش_MIME_ابليكاتيون_HTTP` | `google.cloud.storage.batch.MIMEApplicationHTTP` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_باتش_باتش` | `google.cloud.storage.batch.Batch` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_باتش_باتش_فينيش` | `google.cloud.storage.batch.Batch.finish` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_باتش_باتش_كورينت` | `google.cloud.storage.batch.Batch.current` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب` | `google.cloud.storage.blob.Blob` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_إنشاء_ريسومابل_وبلود_سيسيون` | `google.cloud.storage.blob.Blob.create_resumable_upload_session` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_احذف` | `google.cloud.storage.blob.Blob.delete` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_افتح` | `google.cloud.storage.blob.Blob.open` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_تيست_يام_بيرميسيونس` | `google.cloud.storage.blob.Blob.test_iam_permissions` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_جلب_يام_بوليسي` | `google.cloud.storage.blob.Blob.get_iam_policy` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_جينيرات_سيجنيد_ورل` | `google.cloud.storage.blob.Blob.generate_signed_url` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_حدّث_ستوراج_كلاس` | `google.cloud.storage.blob.Blob.update_storage_class` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_دونلود_إلى_فيلينام` | `google.cloud.storage.blob.Blob.download_to_filename` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_دونلود_إلى_ملف` | `google.cloud.storage.blob.Blob.download_to_file` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_دونلود_اس_بايتات` | `google.cloud.storage.blob.Blob.download_as_bytes` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_دونلود_اس_نص` | `google.cloud.storage.blob.Blob.download_as_string` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_دونلود_اس_نص_2` | `google.cloud.storage.blob.Blob.download_as_text` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_ريوريت` | `google.cloud.storage.blob.Blob.rewrite` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_ضبط_يام_بوليسي` | `google.cloud.storage.blob.Blob.set_iam_policy` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_فروم_نص` | `google.cloud.storage.blob.Blob.from_string` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_فروم_وري` | `google.cloud.storage.blob.Blob.from_uri` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_كومبوس` | `google.cloud.storage.blob.Blob.compose` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_ماك_بريفات` | `google.cloud.storage.blob.Blob.make_private` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_ماك_بوبليك` | `google.cloud.storage.blob.Blob.make_public` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_مسار_هيلبير` | `google.cloud.storage.blob.Blob.path_helper` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_وبلود_فروم_فيلينام` | `google.cloud.storage.blob.Blob.upload_from_filename` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_وبلود_فروم_ملف` | `google.cloud.storage.blob.Blob.upload_from_file` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_وبلود_فروم_نص` | `google.cloud.storage.blob.Blob.upload_from_string` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_بلوب_يكسيستس` | `google.cloud.storage.blob.Blob.exists` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_ريتينتيون` | `google.cloud.storage.blob.Retention` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_ريتينتيون_فروم_ابي_ريبر` | `google.cloud.storage.blob.Retention.from_api_repr` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_وبجيكت_كوستوم_كونتيكست_بيلود` | `google.cloud.storage.blob.ObjectCustomContextPayload` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_وبجيكت_كونتيكستس` | `google.cloud.storage.blob.ObjectContexts` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_وبجيكت_كونتيكستس_فروم_ابي_ريبر` | `google.cloud.storage.blob.ObjectContexts.from_api_repr` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_IAM_كونفيجوراتيون` | `google.cloud.storage.bucket.IAMConfiguration` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_IAM_كونفيجوراتيون_فروم_ابي_ريبر` | `google.cloud.storage.bucket.IAMConfiguration.from_api_repr` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت` | `google.cloud.storage.bucket.Bucket` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_أضف_ليفيسيكل_ابورت_ينكومبليت_مولتيبارت_وبلود_رول` | `google.cloud.storage.bucket.Bucket.add_lifecycle_abort_incomplete_multipart_upload_rule` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_أضف_ليفيسيكل_احذف_رول` | `google.cloud.storage.bucket.Bucket.add_lifecycle_delete_rule` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_أضف_ليفيسيكل_ضبط_ستوراج_كلاس_رول` | `google.cloud.storage.bucket.Bucket.add_lifecycle_set_storage_class_rule` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_إنشاء` | `google.cloud.storage.bucket.Bucket.create` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_احذف` | `google.cloud.storage.bucket.Bucket.delete` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_احذف_بلوب` | `google.cloud.storage.bucket.Bucket.delete_blob` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_احذف_بلوبس` | `google.cloud.storage.bucket.Bucket.delete_blobs` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_امسح_ليفيسيكل_روليس` | `google.cloud.storage.bucket.Bucket.clear_lifecycle_rules` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_امسح_ليفيسيل_روليس` | `google.cloud.storage.bucket.Bucket.clear_lifecyle_rules` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_انسخ_بلوب` | `google.cloud.storage.bucket.Bucket.copy_blob` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_باتش` | `google.cloud.storage.bucket.Bucket.patch` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_بلوب` | `google.cloud.storage.bucket.Bucket.blob` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_تيست_يام_بيرميسيونس` | `google.cloud.storage.bucket.Bucket.test_iam_permissions` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_جلب_بلوب` | `google.cloud.storage.bucket.Bucket.get_blob` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_جلب_تسجيل` | `google.cloud.storage.bucket.Bucket.get_logging` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_جلب_نوتيفيكاتيون` | `google.cloud.storage.bucket.Bucket.get_notification` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_جلب_يام_بوليسي` | `google.cloud.storage.bucket.Bucket.get_iam_policy` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_جينيرات_سيجنيد_ورل` | `google.cloud.storage.bucket.Bucket.generate_signed_url` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_جينيرات_وبلود_بوليسي` | `google.cloud.storage.bucket.Bucket.generate_upload_policy` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_حدّث` | `google.cloud.storage.bucket.Bucket.update` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_ديسابل_تسجيل` | `google.cloud.storage.bucket.Bucket.disable_logging` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_ديسابل_ويبسيت` | `google.cloud.storage.bucket.Bucket.disable_website` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_ريستور_بلوب` | `google.cloud.storage.bucket.Bucket.restore_blob` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_ريلود` | `google.cloud.storage.bucket.Bucket.reload` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_رينام_بلوب` | `google.cloud.storage.bucket.Bucket.rename_blob` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_ضبط_يام_بوليسي` | `google.cloud.storage.bucket.Bucket.set_iam_policy` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_فروم_نص` | `google.cloud.storage.bucket.Bucket.from_string` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_فروم_وري` | `google.cloud.storage.bucket.Bucket.from_uri` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_قائمة_بلوبس` | `google.cloud.storage.bucket.Bucket.list_blobs` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_قائمة_نوتيفيكاتيونس` | `google.cloud.storage.bucket.Bucket.list_notifications` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_قفل_ريتينتيون_بوليسي` | `google.cloud.storage.bucket.Bucket.lock_retention_policy` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_كونفيجور_ويبسيت` | `google.cloud.storage.bucket.Bucket.configure_website` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_ماك_بريفات` | `google.cloud.storage.bucket.Bucket.make_private` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_ماك_بوبليك` | `google.cloud.storage.bucket.Bucket.make_public` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_مسار_هيلبير` | `google.cloud.storage.bucket.Bucket.path_helper` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_موف_بلوب` | `google.cloud.storage.bucket.Bucket.move_blob` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_نوتيفيكاتيون` | `google.cloud.storage.bucket.Bucket.notification` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_يكسيستس` | `google.cloud.storage.bucket.Bucket.exists` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_ينابل_تسجيل` | `google.cloud.storage.bucket.Bucket.enable_logging` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_ينكريبتيون` | `google.cloud.storage.bucket.BucketEncryption` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوكيت_ينكريبتيون_فروم_ابي_ريبر` | `google.cloud.storage.bucket.BucketEncryption.from_api_repr` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_سوفت_احذف_بوليسي` | `google.cloud.storage.bucket.SoftDeletePolicy` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_سوفت_احذف_بوليسي_فروم_ابي_ريبر` | `google.cloud.storage.bucket.SoftDeletePolicy.from_api_repr` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_ليفيسيكل_رول_ابورت_ينكومبليت_مولتيبارت_وبلود` | `google.cloud.storage.bucket.LifecycleRuleAbortIncompleteMultipartUpload` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_ليفيسيكل_رول_ابورت_ينكومبليت_مولتيبارت_وبلود_فروم_ابي_ريبر` | `google.cloud.storage.bucket.LifecycleRuleAbortIncompleteMultipartUpload.from_api_repr` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_ليفيسيكل_رول_احذف` | `google.cloud.storage.bucket.LifecycleRuleDelete` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_ليفيسيكل_رول_احذف_فروم_ابي_ريبر` | `google.cloud.storage.bucket.LifecycleRuleDelete.from_api_repr` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_ليفيسيكل_رول_ضبط_ستوراج_كلاس` | `google.cloud.storage.bucket.LifecycleRuleSetStorageClass` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_ليفيسيكل_رول_ضبط_ستوراج_كلاس_فروم_ابي_ريبر` | `google.cloud.storage.bucket.LifecycleRuleSetStorageClass.from_api_repr` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_ليفيسيكل_رول_كونديتيونس` | `google.cloud.storage.bucket.LifecycleRuleConditions` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_ليفيسيكل_رول_كونديتيونس_فروم_ابي_ريبر` | `google.cloud.storage.bucket.LifecycleRuleConditions.from_api_repr` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_ينكريبتيون_ينفورسيمينت_إعداد` | `google.cloud.storage.bucket.EncryptionEnforcementConfig` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_ينكريبتيون_ينفورسيمينت_إعداد_فروم_ابي_ريبر` | `google.cloud.storage.bucket.EncryptionEnforcementConfig.from_api_repr` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_ترانسفير_ماناجير_دونلود_تشونكس_كونكورينتلي` | `google.cloud.storage.transfer_manager.download_chunks_concurrently` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_ترانسفير_ماناجير_دونلود_كثير` | `google.cloud.storage.transfer_manager.download_many` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_ترانسفير_ماناجير_دونلود_كثير_إلى_مسار` | `google.cloud.storage.transfer_manager.download_many_to_path` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_ترانسفير_ماناجير_وبلود_تشونكس_كونكورينتلي` | `google.cloud.storage.transfer_manager.upload_chunks_concurrently` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_ترانسفير_ماناجير_وبلود_كثير` | `google.cloud.storage.transfer_manager.upload_many` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_ترانسفير_ماناجير_وبلود_كثير_فروم_فيليناميس` | `google.cloud.storage.transfer_manager.upload_many_from_filenames` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_جربك_كلينت_جربك_كلينت` | `google.cloud.storage.grpc_client.GrpcClient` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_بلوب_ريدير` | `google.cloud.storage.fileio.BlobReader` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_بلوب_ريدير_أغلق` | `google.cloud.storage.fileio.BlobReader.close` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_بلوب_ريدير_ابحث` | `google.cloud.storage.fileio.BlobReader.seek` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_بلوب_ريدير_اقرأ` | `google.cloud.storage.fileio.BlobReader.read` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_بلوب_ريدير_اقرأ_1` | `google.cloud.storage.fileio.BlobReader.read1` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_بلوب_ريدير_ريدابل` | `google.cloud.storage.fileio.BlobReader.readable` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_بلوب_ريدير_سيكابل` | `google.cloud.storage.fileio.BlobReader.seekable` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_بلوب_ريدير_وريتابل` | `google.cloud.storage.fileio.BlobReader.writable` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_بلوب_وريتير` | `google.cloud.storage.fileio.BlobWriter` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_بلوب_وريتير_أغلق` | `google.cloud.storage.fileio.BlobWriter.close` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_بلوب_وريتير_اكتب` | `google.cloud.storage.fileio.BlobWriter.write` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_بلوب_وريتير_تيرمينات` | `google.cloud.storage.fileio.BlobWriter.terminate` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_بلوب_وريتير_تيل` | `google.cloud.storage.fileio.BlobWriter.tell` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_بلوب_وريتير_ريدابل` | `google.cloud.storage.fileio.BlobWriter.readable` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_بلوب_وريتير_سيكابل` | `google.cloud.storage.fileio.BlobWriter.seekable` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_بلوب_وريتير_فلوش` | `google.cloud.storage.fileio.BlobWriter.flush` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_بلوب_وريتير_وريتابل` | `google.cloud.storage.fileio.BlobWriter.writable` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_منزلق_بوفير` | `google.cloud.storage.fileio.SlidingBuffer` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_منزلق_بوفير_أغلق` | `google.cloud.storage.fileio.SlidingBuffer.close` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_منزلق_بوفير_ابحث` | `google.cloud.storage.fileio.SlidingBuffer.seek` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_منزلق_بوفير_اقرأ` | `google.cloud.storage.fileio.SlidingBuffer.read` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_منزلق_بوفير_اكتب` | `google.cloud.storage.fileio.SlidingBuffer.write` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_منزلق_بوفير_تيل` | `google.cloud.storage.fileio.SlidingBuffer.tell` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_منزلق_بوفير_فلوش` | `google.cloud.storage.fileio.SlidingBuffer.flush` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_كلينت_كلينت` | `google.cloud.storage.client.Client` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_كلينت_كلينت_أغلق` | `google.cloud.storage.client.Client.close` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_كلينت_كلينت_إنشاء_انونيماوس_كلينت` | `google.cloud.storage.client.Client.create_anonymous_client` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_كلينت_كلينت_إنشاء_بوكيت` | `google.cloud.storage.client.Client.create_bucket` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_كلينت_كلينت_إنشاء_هماك_مفتاح` | `google.cloud.storage.client.Client.create_hmac_key` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_كلينت_كلينت_باتش` | `google.cloud.storage.client.Client.batch` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_كلينت_كلينت_بوكيت` | `google.cloud.storage.client.Client.bucket` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_كلينت_كلينت_جلب_بوكيت` | `google.cloud.storage.client.Client.get_bucket` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_كلينت_كلينت_جلب_سيرفيك_اكاونت_يميل` | `google.cloud.storage.client.Client.get_service_account_email` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_كلينت_كلينت_جلب_هماك_مفتاح_ميتاداتا` | `google.cloud.storage.client.Client.get_hmac_key_metadata` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_كلينت_كلينت_جينيرات_سيجنيد_بوست_بوليسي_ف_4` | `google.cloud.storage.client.Client.generate_signed_post_policy_v4` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_كلينت_كلينت_حدّث_وسير_اجينت` | `google.cloud.storage.client.Client.update_user_agent` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_كلينت_كلينت_دونلود_بلوب_إلى_ملف` | `google.cloud.storage.client.Client.download_blob_to_file` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_كلينت_كلينت_ريستور_بوكيت` | `google.cloud.storage.client.Client.restore_bucket` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_كلينت_كلينت_قائمة_بلوبس` | `google.cloud.storage.client.Client.list_blobs` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_كلينت_كلينت_قائمة_بوكيتس` | `google.cloud.storage.client.Client.list_buckets` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_كلينت_كلينت_قائمة_هماك_مفاتيح` | `google.cloud.storage.client.Client.list_hmac_keys` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_كلينت_كلينت_لوكوب_بوكيت` | `google.cloud.storage.client.Client.lookup_bucket` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_نوتيفيكاتيون_بوكيت_نوتيفيكاتيون` | `google.cloud.storage.notification.BucketNotification` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_نوتيفيكاتيون_بوكيت_نوتيفيكاتيون_إنشاء` | `google.cloud.storage.notification.BucketNotification.create` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_نوتيفيكاتيون_بوكيت_نوتيفيكاتيون_احذف` | `google.cloud.storage.notification.BucketNotification.delete` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_نوتيفيكاتيون_بوكيت_نوتيفيكاتيون_ريلود` | `google.cloud.storage.notification.BucketNotification.reload` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_نوتيفيكاتيون_بوكيت_نوتيفيكاتيون_فروم_ابي_ريبر` | `google.cloud.storage.notification.BucketNotification.from_api_repr` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_نوتيفيكاتيون_بوكيت_نوتيفيكاتيون_يكسيستس` | `google.cloud.storage.notification.BucketNotification.exists` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_هماك_مفتاح_HMAC_مفتاح_ميتاداتا` | `google.cloud.storage.hmac_key.HMACKeyMetadata` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_هماك_مفتاح_HMAC_مفتاح_ميتاداتا_احذف` | `google.cloud.storage.hmac_key.HMACKeyMetadata.delete` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_هماك_مفتاح_HMAC_مفتاح_ميتاداتا_حدّث` | `google.cloud.storage.hmac_key.HMACKeyMetadata.update` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_هماك_مفتاح_HMAC_مفتاح_ميتاداتا_ريلود` | `google.cloud.storage.hmac_key.HMACKeyMetadata.reload` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_هماك_مفتاح_HMAC_مفتاح_ميتاداتا_يكسيستس` | `google.cloud.storage.hmac_key.HMACKeyMetadata.exists` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_يب_صفّي_IP_صفّي` | `google.cloud.storage.ip_filter.IPFilter` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_يب_صفّي_بوبليك_نيتورك_ساورك` | `google.cloud.storage.ip_filter.PublicNetworkSource` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_يب_صفّي_فبك_نيتورك_ساورك` | `google.cloud.storage.ip_filter.VpcNetworkSource` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_يكسيبتيونس_بيانات_كوروبتيون` | `google.cloud.storage.exceptions.DataCorruption` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_يكسيبتيونس_ينفاليد_ريسبونس` | `google.cloud.storage.exceptions.InvalidResponse` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_يكسيبتيونس_ينفاليد_مسار_خطأ` | `google.cloud.storage.exceptions.InvalidPathError` | دالة |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_MULTI_ريجيونال_ليجاسي_ستوراج_CLASS` | `google.cloud.storage.blob.MULTI_REGIONAL_LEGACY_STORAGE_CLASS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_ارتشيف_ستوراج_CLASS` | `google.cloud.storage.blob.ARCHIVE_STORAGE_CLASS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_ريجيونال_ليجاسي_ستوراج_CLASS` | `google.cloud.storage.blob.REGIONAL_LEGACY_STORAGE_CLASS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_ستاندارد_ستوراج_CLASS` | `google.cloud.storage.blob.STANDARD_STORAGE_CLASS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_كولدلين_ستوراج_CLASS` | `google.cloud.storage.blob.COLDLINE_STORAGE_CLASS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_بلوب_نيرلين_ستوراج_CLASS` | `google.cloud.storage.blob.NEARLINE_STORAGE_CLASS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_DUAL_ريجيون_لوكاتيون_TYPE` | `google.cloud.storage.bucket.DUAL_REGION_LOCATION_TYPE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_MULTI_ريجيون_لوكاتيون_TYPE` | `google.cloud.storage.bucket.MULTI_REGION_LOCATION_TYPE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_MULTI_ريجيونال_ليجاسي_ستوراج_CLASS` | `google.cloud.storage.bucket.MULTI_REGIONAL_LEGACY_STORAGE_CLASS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_NONE_بيلود_فورمات` | `google.cloud.storage.bucket.NONE_PAYLOAD_FORMAT` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_ارتشيف_ستوراج_CLASS` | `google.cloud.storage.bucket.ARCHIVE_STORAGE_CLASS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_بوبليك_اكسيس_بريفينتيون_ينهيريتيد` | `google.cloud.storage.bucket.PUBLIC_ACCESS_PREVENTION_INHERITED` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_دورابل_ريدوسيد_افيلابيليتي_ليجاسي_ستوراج_CLASS` | `google.cloud.storage.bucket.DURABLE_REDUCED_AVAILABILITY_LEGACY_STORAGE_CLASS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_ريجيون_لوكاتيون_TYPE` | `google.cloud.storage.bucket.REGION_LOCATION_TYPE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_ريجيونال_ليجاسي_ستوراج_CLASS` | `google.cloud.storage.bucket.REGIONAL_LEGACY_STORAGE_CLASS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_ستاندارد_ستوراج_CLASS` | `google.cloud.storage.bucket.STANDARD_STORAGE_CLASS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_كولدلين_ستوراج_CLASS` | `google.cloud.storage.bucket.COLDLINE_STORAGE_CLASS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_نيرلين_ستوراج_CLASS` | `google.cloud.storage.bucket.NEARLINE_STORAGE_CLASS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_ينفورسيمينت_MODE_FULLY_ريستريكتيد` | `google.cloud.storage.bucket.ENFORCEMENT_MODE_FULLY_RESTRICTED` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_بوكيت_ينفورسيمينت_MODE_NOT_ريستريكتيد` | `google.cloud.storage.bucket.ENFORCEMENT_MODE_NOT_RESTRICTED` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_ترانسفير_ماناجير_MAX_كرك32ك_ZERO_ARRAY_SIZE` | `google.cloud.storage.transfer_manager.MAX_CRC32C_ZERO_ARRAY_SIZE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_ترانسفير_ماناجير_TM_افتراضي_CHUNK_SIZE` | `google.cloud.storage.transfer_manager.TM_DEFAULT_CHUNK_SIZE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_ترانسفير_ماناجير_افتراضي_MAX_وركيرس` | `google.cloud.storage.transfer_manager.DEFAULT_MAX_WORKERS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_ترانسفير_ماناجير_بروسيس` | `google.cloud.storage.transfer_manager.PROCESS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_ترانسفير_ماناجير_ثريد` | `google.cloud.storage.transfer_manager.THREAD` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_ترانسفير_ماناجير_دونلود_كرك32ك_ميسماتش_تيمبلات` | `google.cloud.storage.transfer_manager.DOWNLOAD_CRC32C_MISMATCH_TEMPLATE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_CHUNK_SIZE_مولتيبل` | `google.cloud.storage.fileio.CHUNK_SIZE_MULTIPLE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_فيليو_افتراضي_CHUNK_SIZE` | `google.cloud.storage.fileio.DEFAULT_CHUNK_SIZE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_كونستانتس_DUAL_ريجيون_لوكاتيون_TYPE` | `google.cloud.storage.constants.DUAL_REGION_LOCATION_TYPE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_كونستانتس_MULTI_ريجيون_لوكاتيون_TYPE` | `google.cloud.storage.constants.MULTI_REGION_LOCATION_TYPE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_كونستانتس_MULTI_ريجيونال_ليجاسي_ستوراج_CLASS` | `google.cloud.storage.constants.MULTI_REGIONAL_LEGACY_STORAGE_CLASS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_كونستانتس_RPO_ASYNC_TURBO` | `google.cloud.storage.constants.RPO_ASYNC_TURBO` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_كونستانتس_RPO_افتراضي` | `google.cloud.storage.constants.RPO_DEFAULT` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_كونستانتس_ارتشيف_ستوراج_CLASS` | `google.cloud.storage.constants.ARCHIVE_STORAGE_CLASS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_كونستانتس_بوبليك_اكسيس_بريفينتيون_ونسبيسيفيد` | `google.cloud.storage.constants.PUBLIC_ACCESS_PREVENTION_UNSPECIFIED` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_كونستانتس_بوبليك_اكسيس_بريفينتيون_ينفورسيد` | `google.cloud.storage.constants.PUBLIC_ACCESS_PREVENTION_ENFORCED` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_كونستانتس_بوبليك_اكسيس_بريفينتيون_ينهيريتيد` | `google.cloud.storage.constants.PUBLIC_ACCESS_PREVENTION_INHERITED` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_كونستانتس_دورابل_ريدوسيد_افيلابيليتي_ليجاسي_ستوراج_CLASS` | `google.cloud.storage.constants.DURABLE_REDUCED_AVAILABILITY_LEGACY_STORAGE_CLASS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_كونستانتس_ريجيون_لوكاتيون_TYPE` | `google.cloud.storage.constants.REGION_LOCATION_TYPE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_كونستانتس_ريجيونال_ليجاسي_ستوراج_CLASS` | `google.cloud.storage.constants.REGIONAL_LEGACY_STORAGE_CLASS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_كونستانتس_ستاندارد_ستوراج_CLASS` | `google.cloud.storage.constants.STANDARD_STORAGE_CLASS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_كونستانتس_كولدلين_ستوراج_CLASS` | `google.cloud.storage.constants.COLDLINE_STORAGE_CLASS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_كونستانتس_نيرلين_ستوراج_CLASS` | `google.cloud.storage.constants.NEARLINE_STORAGE_CLASS` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_كونستانتس_ينفورسيمينت_MODE_FULLY_ريستريكتيد` | `google.cloud.storage.constants.ENFORCEMENT_MODE_FULLY_RESTRICTED` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_كونستانتس_ينفورسيمينت_MODE_NOT_ريستريكتيد` | `google.cloud.storage.constants.ENFORCEMENT_MODE_NOT_RESTRICTED` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_نوتيفيكاتيون_JSON_API_V1_بيلود_فورمات` | `google.cloud.storage.notification.JSON_API_V1_PAYLOAD_FORMAT` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_نوتيفيكاتيون_NONE_بيلود_فورمات` | `google.cloud.storage.notification.NONE_PAYLOAD_FORMAT` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_نوتيفيكاتيون_وبجيكت_احذف_EVENT_TYPE` | `google.cloud.storage.notification.OBJECT_DELETE_EVENT_TYPE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_نوتيفيكاتيون_وبجيكت_ارتشيف_EVENT_TYPE` | `google.cloud.storage.notification.OBJECT_ARCHIVE_EVENT_TYPE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_نوتيفيكاتيون_وبجيكت_فيناليز_EVENT_TYPE` | `google.cloud.storage.notification.OBJECT_FINALIZE_EVENT_TYPE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_نوتيفيكاتيون_وبجيكت_ميتاداتا_حدّث_EVENT_TYPE` | `google.cloud.storage.notification.OBJECT_METADATA_UPDATE_EVENT_TYPE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_هماك_مفتاح_HMAC_مفتاح_ميتاداتا_اكتيف_STATE` | `google.cloud.storage.hmac_key.HMACKeyMetadata.ACTIVE_STATE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_هماك_مفتاح_HMAC_مفتاح_ميتاداتا_ديليتيد_STATE` | `google.cloud.storage.hmac_key.HMACKeyMetadata.DELETED_STATE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_هماك_مفتاح_HMAC_مفتاح_ميتاداتا_يناكتيف_STATE` | `google.cloud.storage.hmac_key.HMACKeyMetadata.INACTIVE_STATE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_ADMIN_ROLE` | `google.cloud.storage.iam.STORAGE_ADMIN_ROLE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_OWNER_ROLE` | `google.cloud.storage.iam.STORAGE_OWNER_ROLE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_بوكيتس_GET` | `google.cloud.storage.iam.STORAGE_BUCKETS_GET` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_بوكيتس_GET_IAM_بوليسي` | `google.cloud.storage.iam.STORAGE_BUCKETS_GET_IAM_POLICY` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_بوكيتس_LIST` | `google.cloud.storage.iam.STORAGE_BUCKETS_LIST` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_بوكيتس_SET_IAM_بوليسي` | `google.cloud.storage.iam.STORAGE_BUCKETS_SET_IAM_POLICY` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_بوكيتس_إنشاء` | `google.cloud.storage.iam.STORAGE_BUCKETS_CREATE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_بوكيتس_احذف` | `google.cloud.storage.iam.STORAGE_BUCKETS_DELETE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_بوكيتس_حدّث` | `google.cloud.storage.iam.STORAGE_BUCKETS_UPDATE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_فيوير_ROLE` | `google.cloud.storage.iam.STORAGE_VIEWER_ROLE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_وبجيكت_ADMIN_ROLE` | `google.cloud.storage.iam.STORAGE_OBJECT_ADMIN_ROLE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_وبجيكت_فيوير_ROLE` | `google.cloud.storage.iam.STORAGE_OBJECT_VIEWER_ROLE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_وبجيكت_كريتور_ROLE` | `google.cloud.storage.iam.STORAGE_OBJECT_CREATOR_ROLE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_وبجيكتس_GET` | `google.cloud.storage.iam.STORAGE_OBJECTS_GET` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_وبجيكتس_GET_IAM_بوليسي` | `google.cloud.storage.iam.STORAGE_OBJECTS_GET_IAM_POLICY` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_وبجيكتس_LIST` | `google.cloud.storage.iam.STORAGE_OBJECTS_LIST` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_وبجيكتس_SET_IAM_بوليسي` | `google.cloud.storage.iam.STORAGE_OBJECTS_SET_IAM_POLICY` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_وبجيكتس_إنشاء` | `google.cloud.storage.iam.STORAGE_OBJECTS_CREATE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_وبجيكتس_احذف` | `google.cloud.storage.iam.STORAGE_OBJECTS_DELETE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_وبجيكتس_حدّث` | `google.cloud.storage.iam.STORAGE_OBJECTS_UPDATE` | ثابت |
| `جوجل_ستورج_كلاود_ستوراج_يام_ستوراج_يديتور_ROLE` | `google.cloud.storage.iam.STORAGE_EDITOR_ROLE` | ثابت |
