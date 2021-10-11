This page describes the current progress for provider support.
- 👍 - the operation is fully implemented
- x  - the provider supports this operation.

A dash (-) means the operation is not yet implemented. If a field is empty, it means the provider does not support the operation.

| Type | Operation | Amazon S3 | Backblaze B2 | Minio | Google GCS |
| ---- |-----------| :-------: | :----------: | :---: | :----------:
| Bucket | CreateBucket | 👍 | x | x | |
| Bucket | DeleteBucket | 👍 | x | x | |
| Bucket | DeleteBucketAnalyticsConfiguration | - |  | | |
| Bucket | DeleteBucketCors | - | x | | |
| Bucket | DeleteBucketEncryption | - | x | | |
| Bucket | DeleteBucketInventoryConfiguration | - |  | | |
| Bucket | DeleteBucketLifecycle | - |  | x | |
| Bucket | DeleteBucketMetricsConfiguration | - |  | | |
| Bucket | DeleteBucketPolicy | - |  | | |
| Bucket | DeleteBucketReplication | - |  | x | |
| Bucket | DeleteBucketTagging | 👍 |  | x | |
| Bucket | DeleteBucketWebsite | - |  | | |
| Bucket | GetBucketAccelerateConfiguration | 👍 |  | | |
| Bucket | GetBucketAcl | - | x | | |
| Bucket | GetBucketAnalyticsConfiguration | - |  | | |
| Bucket | GetBucketCors | - | x | | |
| Bucket | GetBucketEncryption | - | x | x | |
| Bucket | GetBucketInventoryConfiguration | - |  | | |
| Bucket | GetBucketLifecycleConfiguration | 👍 |  | x | |
| Bucket | GetBucketLocation | - | x | | |
| Bucket | GetBucketLogging | - |  | | |
| Bucket | GetBucketMetricsConfiguration | - |  | | |
| Bucket | GetBucketNotificationConfiguration | - |  | x | |
| Bucket | GetBucketPolicy | - |  | x | |
| Bucket | GetBucketPolicyStatus | - |  | | |
| Bucket | GetBucketReplication | - |  | x | |
| Bucket | GetBucketRequestPayment | - |  | | |
| Bucket | GetBucketTagging | 👍 |  | x | |
| Bucket | GetBucketVersioning | 👍 | x | x | |
| Bucket | GetBucketWebsite | - |  | | |
| Bucket | GetObjectLockConfiguration | 👍 | x | x | |
| Bucket | HeadBucket | 👍 | x | x | |
| Bucket | ListBucketAnalyticsConfigurations | - |  | | |
| Bucket | ListBucketInventoryConfigurations | - |  | | |
| Bucket | ListBucketMetricsConfigurations | - |  | | |
| Bucket | ListBuckets | 👍 | x | x | |
| Bucket | PutBucketAccelerateConfiguration | 👍 |  | | |
| Bucket | PutBucketAcl | - | x | | |
| Bucket | PutBucketAnalyticsConfiguration | - |  | | |
| Bucket | PutBucketCors | - | x | | |
| Bucket | PutBucketEncryption | - | x | x | |
| Bucket | PutBucketInventoryConfiguration | - |  | | |
| Bucket | PutBucketLifecycleConfiguration | 👍 |  | x | |
| Bucket | PutBucketLogging | - |  | | |
| Bucket | PutBucketMetricsConfiguration | - |  | | |
| Bucket | PutBucketNotificationConfiguration | - |  | x | |
| Bucket | PutBucketPolicy | - |  | x | |
| Bucket | PutBucketReplication | - |  | x | |
| Bucket | PutBucketRequestPayment | - |  | | |
| Bucket | PutBucketTagging | 👍 |  | x | |
| Bucket | PutBucketVersioning  | 👍 |  | x | |
| Bucket | PutBucketWebsite | - |  | | |
| Bucket | PutObjectLockConfiguration | 👍 | x | x | |
| Object | AbortMultipartUpload | 👍 | x | x | |
| Object | CompleteMultipartUpload | 👍 | x | x | |
| Object | CopyObject | 👍 | x | x | |
| Object | CreateMultipartUpload | 👍 | x | x | |
| Object | DeleteObject | 👍 | x | x | |
| Object | DeleteObjects | 👍 | x | x | |
| Object | DeleteObjectTagging | - |  | x | |
| Object | DeletePublicAccessBlock | - |  | | |
| Object | GetObject | 👍 | x | x | |
| Object | GetObjectAcl | 👍 | x | | |
| Object | GetObjectLegalHold | 👍 | x | x | |
| Object | GetObjectRetention | - | x | x | |
| Object | GetObjectTagging | - |  | x | |
| Object | GetObjectTorrent | - |  | | |
| Object | GetPublicAccessBlock | - |  | | |
| Object | HeadObject | 👍 | x | x | |
| Object | ListMultipartUploads | 👍 | x | x | |
| Object | ListObjectsV2 | 👍 | x | x | |
| Object | ListObjectVersions | 👍 | x | x | |
| Object | ListParts | 👍 | x | x | |
| Object | PutObject | 👍 | x | x | |
| Object | PutObjectAcl | 👍 | x | | |
| Object | PutObjectLegalHold | 👍 | x | x | |
| Object | PutObjectRetention | - | x | x | |
| Object | PutObjectTagging | - |  | x | |
| Object | PutPublicAccessBlock | - |  | | |
| Object | RestoreObject | 👍 |  | | |
| Object | SelectObjectContent | - |  | x | |
| Object | UploadPart | 👍 | x | x | |
| Object | UploadPartCopy | - | x | x | |