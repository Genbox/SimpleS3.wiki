SimpleS3 comes in 2 variants:

1. Free - Everyone can use this variant, except for commercial projects with a paid product.
2. Commercial - Contains a lot of extra features. Only commercial sponsors may use this version.

Here is a list of features included in the commercial version.

### Commercial providers
SimpleS3 supports multiple providers and more will be added in the future. Currently, we have the following commercial-only providers:

- Backblaze B2

### Encryption support in ProfileManager
[ProfileManager](https://github.com/Genbox/SimpleS3/tree/master/src/SimpleS3.Extensions.ProfileManager) is an extension that can handle credentials for you. It supports writing credentials to disk in a profile directory you choose.

In the commercial version, you get 2 additional features:
1. On-disk encryption - Your secret access keys will be stored using [Microsoft.AspNetCore.DataProtection](https://www.nuget.org/packages/Microsoft.AspNetCore.DataProtection/). It automatically rotates encryption keys with strong crypto to keep your keys secure.
2. In-memory encryption - Your access key is stored in an encrypted format until it is needed, then it is decrypted, used and the decrypted key is cleared from memory. This protects against same-host memory credential-stealing attacks.

### Commercial Extensions
Amazon has certain constraints, such as buckets needs to be empty before you can delete them, but when you try to delete the objects, you will find that you have to list all versions of the objects and delete those too. A simple task can easily become a huge mess, and sometimes you just want it to work.

With the commercial extensions, you'll get just that. We have the following extensions:

#### Buckets
- **ListAllBuckets** - Amazon can only list 1000 buckets at the time

#### Objects
- DeleteAllObjects
- ListAllObjects

#### Multipart
- MultipartDownload
- MultipartUpload

### Object pools