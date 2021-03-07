See the [official S3 API docs](https://docs.aws.amazon.com/en_pv/AmazonS3/latest/API/API_Operations_Amazon_Simple_Storage_Service.html) for more info on each of the functions.

### Bucket operations
* [x] CreateBucket
* [x] DeleteBucket
* [ ] DeleteBucketAnalyticsConfiguration
* [ ] DeleteBucketCors
* [ ] DeleteBucketEncryption
* [ ] DeleteBucketInventoryConfiguration
* [ ] DeleteBucketLifecycle
* [ ] DeleteBucketMetricsConfiguration
* [ ] DeleteBucketPolicy
* [ ] DeleteBucketReplication
* [x] DeleteBucketTagging
* [ ] DeleteBucketWebsite
* [x] GetBucketAccelerateConfiguration
* [ ] GetBucketAcl
* [ ] GetBucketAnalyticsConfiguration
* [ ] GetBucketCors
* [ ] GetBucketEncryption
* [ ] GetBucketInventoryConfiguration
* [ ] GetBucketLifecycle
* [ ] GetBucketLifecycleConfiguration
* [ ] GetBucketLocation
* [ ] GetBucketLogging
* [ ] GetBucketMetricsConfiguration
* [ ] GetBucketNotification
* [ ] GetBucketNotificationConfiguration
* [ ] GetBucketPolicy
* [ ] GetBucketPolicyStatus
* [ ] GetBucketReplication
* [ ] GetBucketRequestPayment
* [x] GetBucketTagging
* [x] GetBucketVersioning
* [ ] GetBucketWebsite
* [x] GetObjectLockConfiguration
* [x] HeadBucket
* [ ] ListBucketAnalyticsConfigurations
* [ ] ListBucketInventoryConfigurations
* [ ] ListBucketMetricsConfigurations
* [x] ListBuckets
* [x] PutBucketAccelerateConfiguration
* [ ] PutBucketAcl
* [ ] PutBucketAnalyticsConfiguration
* [ ] PutBucketCors
* [ ] PutBucketEncryption
* [ ] PutBucketInventoryConfiguration
* [x] PutBucketLifecycleConfiguration
* [ ] PutBucketLogging
* [ ] PutBucketMetricsConfiguration
* [ ] PutBucketNotificationConfiguration
* [ ] PutBucketPolicy
* [ ] PutBucketReplication
* [ ] PutBucketRequestPayment
* [x] PutBucketTagging
* [x] PutBucketVersioning 
* [ ] PutBucketWebsite

### Object operations
* [x] AbortMultipartUpload
* [x] CompleteMultipartUpload
* [x] CopyObject
* [x] CreateMultipartUpload
* [x] DeleteObject
* [x] DeleteObjects
* [ ] DeleteObjectTagging
* [ ] DeletePublicAccessBlock
* [x] GetObject
* [x] GetObjectAcl
* [x] GetObjectLegalHold
* [ ] GetObjectRetention
* [ ] GetObjectTagging
* [ ] GetObjectTorrent
* [ ] GetPublicAccessBlock
* [x] HeadObject
* [x] ListMultipartUploads
* [x] ListObjectsV2
* [x] ListObjectVersions
* [x] ListParts
* [x] PutObject
* [x] PutObjectAcl
* [x] PutObjectLegalHold
* [x] PutObjectLockConfiguration
* [ ] PutObjectRetention
* [ ] PutObjectTagging
* [ ] PutPublicAccessBlock
* [x] RestoreObject
* [ ] SelectObjectContent
* [x] UploadPart
* [ ] UploadPartCopy

### Deprecated
These are not going to be implemented as they are deprecated.

* PutBucketLifecycle - Use PutBucketLifecycleConfiguration instead
* PutBucketNotification - Use PutBucketNotificationConfiguration instead
* ListObjects - Use ListObjectsV2 instead