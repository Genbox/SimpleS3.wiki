Amazon already created a library for S3 that can be [found here](https://github.com/aws/aws-sdk-net). While it is a great API for a lot of people, I found it had a lot of problems:

1. It [does not work](https://github.com/aws/aws-sdk-net/issues/933) with third-party services such as Wasabi and Minio.
2. It is very confusing to use for newcomers. You have to click through 10 pages of documentation to see how to use the API or where to get an API key.
3. It is HUGE in size. The NuGet package is 3.6 MB and the S3 assembly in itself is 520 kb.
4. It is not built with simplicity in mind. You have to do a lot of guesswork to use certain features. For example, if you want to add a [KMS encryption context](https://docs.aws.amazon.com/en_pv/AmazonS3/latest/dev/UsingKMSEncryption.html) to an object, you have to figure out the format, then JSON encode it, then base64 encode it and give it to the [longest named property ever](https://github.com/aws/aws-sdk-net/blob/ffc1a89f9c0de8cc710b05e183b2d2a916a4ffb5/sdk/src/Services/S3/Custom/Model/InitiateMultipartUploadResponse.cs#L139).
5. It is not secure!
    - It stores the [secret access key as a string](https://ianqvist.blogspot.com/2019/06/strings-from-security-perspective.html).
    - It [never clears](https://github.com/aws/aws-sdk-net/blob/c31ab2fd0e6335c410009d79d5d6648324ce8e33/sdk/src/Core/Amazon.Runtime/Internal/Auth/AWS4Signer.cs#L351) the [derived key](https://github.com/aws/aws-sdk-net/blob/c31ab2fd0e6335c410009d79d5d6648324ce8e33/sdk/src/Core/Amazon.Runtime/Internal/Auth/AWS4Signer.cs#L1182) material
    - It does not support in-memory protections
    - It does not support secure profile storage
6. It is not designed for dependency injection
    - Everything is just blobs of code. No real layering of abstractions or componentization
    - No logger abstractions make it difficult to integrate
    - No interfaces make it hard to mock certain features
7. It is not designed for high-performance, low-memory scenarios. The garbage collector withs on overtime trying to keep up with the millions of objects being created. Memory usage is quite high because of it.
8. It has very little client-side validation and as a result, it relies on server-side validation. This means a lot of wasted bandwidth on requests. SimpleS3 is designed to validate as much as possible before sending the request.

To solve the problems above, I created this library as an alternative to the official S3 library. I think S3 is a great service and everyone should be able to use it with ease, without sacrificing security, performance or flexibility.