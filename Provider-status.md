This page describes the current progress for provider support.
- x: means the provider supports this operation.
- dash (-): means the operation is not yet implemented.
- empty: means the provider does not support the operation.

| Type | Operation | Amazon S3 | Backblaze B2 | Minio | Google GCS |
| ---- |-----------| :-------: | :----------: | :---: | :----------:
| Bucket | CreateBucket | x | x | x | x |
| Bucket | DeleteBucket | x | x | x | x |
| Bucket | DeleteBucketAnalyticsConfiguration | - | | | |
| Bucket | DeleteBucketCors | - | x | | |
| Bucket | DeleteBucketEncryption | - | x | | |
| Bucket | DeleteBucketInventoryConfiguration | - | | | |
| Bucket | DeleteBucketLifecycle | - | | x | |
| Bucket | DeleteBucketMetricsConfiguration | - | | | |
| Bucket | DeleteBucketPolicy | - | | | |
| Bucket | DeleteBucketReplication | - | | x | |
| Bucket | DeleteBucketTagging | x | | x | |
| Bucket | DeleteBucketWebsite | - | | | |
| Bucket | GetBucketAccelerateConfiguration | x | | | |
| Bucket | GetBucketAcl | - | x | | x |
| Bucket | GetBucketAnalyticsConfiguration | - | | | |
| Bucket | GetBucketCors | - | x | | x |
| Bucket | GetBucketEncryption | - | x | x | x |
| Bucket | GetBucketInventoryConfiguration | - | | | |
| Bucket | GetBucketLifecycleConfiguration | x | | x | x |
| Bucket | GetBucketLocation | - | x | | x |
| Bucket | GetBucketLogging | - | | | x |
| Bucket | GetBucketMetricsConfiguration | - | | | |
| Bucket | GetBucketNotificationConfiguration | - | | x | |
| Bucket | GetBucketPolicy | - | | x | |
| Bucket | GetBucketPolicyStatus | - | | | |
| Bucket | GetBucketReplication | - | | x | |
| Bucket | GetBucketRequestPayment | - | | | |
| Bucket | GetBucketTagging | x | | x | |
| Bucket | GetBucketVersioning | x | x | x | x |
| Bucket | GetBucketWebsite | - | | | x |
| Bucket | GetObjectLockConfiguration | x | x | x | |
| Bucket | HeadBucket | x | x | x | x |
| Bucket | ListBucketAnalyticsConfigurations | - | | | |
| Bucket | ListBucketInventoryConfigurations | - | | | |
| Bucket | ListBucketMetricsConfigurations | - | | | |
| Bucket | ListBuckets | x | x | x | x |
| Bucket | PutBucketAccelerateConfiguration | x | | | |
| Bucket | PutBucketAcl | - | x | | x |
| Bucket | PutBucketAnalyticsConfiguration | - | | | |
| Bucket | PutBucketCors | - | x | | x |
| Bucket | PutBucketEncryption | - | x | x | x |
| Bucket | PutBucketInventoryConfiguration | - | | | |
| Bucket | PutBucketLifecycleConfiguration | x | | x | x |
| Bucket | PutBucketLogging | - | | | x |
| Bucket | PutBucketMetricsConfiguration | - | | | |
| Bucket | PutBucketNotificationConfiguration | - | | x | |
| Bucket | PutBucketPolicy | - | | x | |
| Bucket | PutBucketReplication | - | | x | |
| Bucket | PutBucketRequestPayment | - | | | |
| Bucket | PutBucketTagging | x | | x | |
| Bucket | PutBucketVersioning  | x | | x | x |
| Bucket | PutBucketWebsite | - | | | x |
| Bucket | PutObjectLockConfiguration | x | x | x | |
| Object | AbortMultipartUpload | x | x | x | x |
| Object | CompleteMultipartUpload | x | x | x | x |
| Object | CopyObject | x | x | x | x |
| Object | CreateMultipartUpload | x | x | x | x |
| Object | DeleteObject | x | x | x | x |
| Object | DeleteObjects | x | x | x | |
| Object | DeleteObjectTagging | - | | x | |
| Object | DeletePublicAccessBlock | - | | | |
| Object | GetObject | x | x | x | x |
| Object | GetObjectAcl | x | x | | |
| Object | GetObjectLegalHold | x | x | x | |
| Object | GetObjectRetention | - | x | x | |
| Object | GetObjectTagging | - | | x | |
| Object | GetObjectTorrent | - | | | |
| Object | GetPublicAccessBlock | - | | | |
| Object | HeadObject | x | x | x | x |
| Object | ListMultipartUploads | x | x | x | x |
| Object | ListObjectsV2 | x | x | x | x |
| Object | ListObjectVersions | x | x | x | |
| Object | ListParts | x | x | x | x |
| Object | PutObject | x | x | x | x |
| Object | PutObjectAcl | x | x | | |
| Object | PutObjectLegalHold | x | x | x | |
| Object | PutObjectRetention | - | x | x | |
| Object | PutObjectTagging | - | | x | |
| Object | PutPublicAccessBlock | - | | | |
| Object | RestoreObject | x | | | |
| Object | SelectObjectContent | - | | x | |
| Object | UploadPart | x | x | x | x |
| Object | UploadPartCopy | - | x | x | |