# s3-apis.json

```json
{
  "smithy": "2.0",
  "metadata": {
    "suppressions": [
      {
        "id": "HttpMethodSemantics",
        "namespace": "*"
      },
      {
        "id": "HttpResponseCodeSemantics",
        "namespace": "*"
      },
      {
        "id": "PaginatedTrait",
        "namespace": "*"
      },
      {
        "id": "HttpHeaderTrait",
        "namespace": "*"
      },
      {
        "id": "HttpUriConflict",
        "namespace": "*"
      },
      {
        "id": "Service",
        "namespace": "*"
      }
    ]
  },
  "shapes": {
    "com.amazonaws.s3#AbortDate": {
      "type": "timestamp"
    },
    "com.amazonaws.s3#AbortIncompleteMultipartUpload": {
      "type": "structure",
      "members": {
        "DaysAfterInitiation": {
          "target": "com.amazonaws.s3#DaysAfterInitiation",
          "traits": {
            "smithy.api#documentation": "<p>Specifies the number of days after which Amazon S3 aborts an incomplete multipart\n         upload.</p>"
          }
        }
      },
      "traits": {
        "smithy.api#documentation": "<p>Specifies the days since the initiation of an incomplete multipart upload that Amazon S3 will\n         wait before permanently removing all parts of the upload. For more information, see <a href=\"https://docs.aws.amazon.com/AmazonS3/latest/dev/mpuoverview.html#mpu-abort-incomplete-mpu-lifecycle-config\">\n            Aborting Incomplete Multipart Uploads Using a Bucket Lifecycle Configuration</a> in\n         the <i>Amazon S3 User Guide</i>.</p>"
      }
    },
    "com.amazonaws.s3#AbortRuleId": {
      "type": "string"
    },
    "com.amazonaws.s3#AccelerateConfiguration": {
      "type": "structure",
      "members": {
        "Status": {
          "target": "com.amazonaws.s3#BucketAccelerateStatus",
          "traits": {
            "smithy.api#documentation": "<p>Specifies the transfer acceleration status of the bucket.</p>"
          }
        }
      },
      "traits": {
        "smithy.api#documentation": "<p>Configures the transfer acceleration state for an Amazon S3 bucket. For more information, see\n            <a href=\"https://docs.aws.amazon.com/AmazonS3/latest/dev/transfer-acceleration.html\">Amazon S3\n            Transfer Acceleration</a> in the <i>Amazon S3 User Guide</i>.</p>"
      }
    },
    "com.amazonaws.s3#AcceptRanges": {
      "type": "string"
    },
    "com.amazonaws.s3#AccessControlPolicy": {
      "type": "structure",
      "members": {
        "Grants": {
          "target": "com.amazonaws.s3#Grants",
          "traits": {
            "smithy.api#documentation": "<p>A list of grants.</p>",
            "smithy.api#xmlName": "AccessControlList"
          }
        },
        "Owner": {
          "target": "com.amazonaws.s3#Owner",
          "traits": {
            "smithy.api#documentation": "<p>Container for the bucket owner's display name and ID.</p>"
          }
        }
      },
      "traits": {
        "smithy.api#documentation": "<p>Contains the elements that set the ACL permissions for an object per grantee.</p>"
      }
    },
    "com.amazonaws.s3#AccessControlTranslation": {
      "type": "structure",
      "members": {
        "Owner": {
          "target": "com.amazonaws.s3#OwnerOverride",
          "traits": {
            "smithy.api#documentation": "<p>Specifies the replica ownership. For default and valid values, see <a href=\"https://docs.aws.amazon.com/AmazonS3/latest/API/RESTBucketPUTreplication.html\">PUT bucket\n            replication</a> in the <i>Amazon S3 API Reference</i>.</p>",
            "smithy.api#required": {}
          }
        }
      },
      "traits": {
        "smithy.api#documentation": "<p>A container for information about access control for replicas.</p>"
      }
    },
    "com.amazonaws.s3#AccessKeyIdValue": {
      "type": "string"
    },
    "com.amazonaws.s3#AccessPointAlias": {
      "type": "boolean"
    },
    "com.amazonaws.s3#AccessPointArn": {
      "type": "string"
    },
    "com.amazonaws.s3#AccountId": {
      "type": "string"
    },
    "com.amazonaws.s3#AllowQuotedRecordDelimiter": {
      "type": "boolean"
    },
    "com.amazonaws.s3#AllowedHeader": {
      "type": "string"
    },
    "com.amazonaws.s3#AllowedHeaders": {
      "type": "list",
      "member": {
        "target": "com.amazonaws.s3#AllowedHeader"
      }
    },
    "com.amazonaws.s3#AllowedMethod": {
      "type": "string"
    },
    "com.amazonaws.s3#AllowedMethods": {
      "type": "list",
      "member": {
        "target": "com.amazonaws.s3#AllowedMethod"
      }
    },
    "com.amazonaws.s3#AllowedOrigin": {
      "type": "string"
    },
    "com.amazonaws.s3#AllowedOrigins": {
      "type": "list",
      "member": {
        "target": "com.amazonaws.s3#AllowedOrigin"
      }
    },
    "com.amazonaws.s3#AmazonS3": {
      "type": "service",
      "version": "2006-03-01",
      "operations": [
        {
          "target": "com.amazonaws.s3#CopyObject"
        },
        {
          "target": "com.amazonaws.s3#CreateBucket"
        },
        {
          "target": "com.amazonaws.s3#CreateBucketMetadataTableConfiguration"
        },
        {
          "target": "com.amazonaws.s3#DeleteBucket"
        },
        {
          "target": "com.amazonaws.s3#DeleteBucketEncryption"
        },
        {
          "target": "com.amazonaws.s3#DeleteBucketLifecycle"
        },
        {
          "target": "com.amazonaws.s3#DeleteBucketOwnershipControls"
        },
        {
          "target": "com.amazonaws.s3#DeleteBucketPolicy"
        },
        {
          "target": "com.amazonaws.s3#DeleteBucketTagging"
        },
        {
          "target": "com.amazonaws.s3#DeleteObject"
        },
        {
          "target": "com.amazonaws.s3#DeleteObjects"
        },
        {
          "target": "com.amazonaws.s3#DeleteObjectTagging"
        },
        {
          "target": "com.amazonaws.s3#DeletePublicAccessBlock"
        },
        {
          "target": "com.amazonaws.s3#GetBucketAcl"
        },
        {
          "target": "com.amazonaws.s3#GetBucketEncryption"
        },
        {
          "target": "com.amazonaws.s3#GetBucketLifecycleConfiguration"
        },
        {
          "target": "com.amazonaws.s3#GetBucketLocation"
        },
        {
          "target": "com.amazonaws.s3#GetBucketLogging"
        },
        {
          "target": "com.amazonaws.s3#GetBucketOwnershipControls"
        },
        {
          "target": "com.amazonaws.s3#GetBucketPolicy"
        },
        {
          "target": "com.amazonaws.s3#GetBucketPolicyStatus"
        },
        {
          "target": "com.amazonaws.s3#GetBucketReplication"
        },
        {
          "target": "com.amazonaws.s3#GetBucketVersioning"
        },
        {
          "target": "com.amazonaws.s3#GetObject"
        },
        {
          "target": "com.amazonaws.s3#GetObjectAcl"
        },
        {
          "target": "com.amazonaws.s3#GetObjectAttributes"
        },
        {
          "target": "com.amazonaws.s3#GetPublicAccessBlock"
        },
        {
          "target": "com.amazonaws.s3#HeadBucket"
        },
        {
          "target": "com.amazonaws.s3#HeadObject"
        },
        {
          "target": "com.amazonaws.s3#ListBuckets"
        },
        {
          "target": "com.amazonaws.s3#ListObjectsV2"
        },
        {
          "target": "com.amazonaws.s3#ListObjectVersions"
        },
        {
          "target": "com.amazonaws.s3#PutBucketAccelerateConfiguration"
        },
        {
          "target": "com.amazonaws.s3#PutBucketAcl"
        },
        {
          "target": "com.amazonaws.s3#PutBucketEncryption"
        },
        {
          "target": "com.amazonaws.s3#PutBucketLifecycleConfiguration"
        },
        {
          "target": "com.amazonaws.s3#PutBucketLogging"
        },
        {
          "target": "com.amazonaws.s3#PutBucketMetricsConfiguration"
        },
        {
          "target": "com.amazonaws.s3#PutBucketOwnershipControls"
        },
        {
          "target": "com.amazonaws.s3#PutBucketPolicy"
        },
        {
          "target": "com.amazonaws.s3#PutBucketReplication"
        },
        {
          "target": "com.amazonaws.s3#PutBucketVersioning"
        },
        {
          "target": "com.amazonaws.s3#PutObject"
        },
        {
          "target": "com.amazonaws.s3#PutObjectAcl"
        },
        {
          "target": "com.amazonaws.s3#PutObjectLockConfiguration"
        },
        {
          "target": "com.amazonaws.s3#PutObjectTagging"
        },
        {
          "target": "com.amazonaws.s3#PutPublicAccessBlock"
        },
        {
          "target": "com.amazonaws.s3#RestoreObject"
        },
        {
          "target": "com.amazonaws.s3#SelectObjectContent"
        },
        {
          "target": "com.amazonaws.s3#UploadPart"
        }

... (truncated, 33570 total lines)
```
