# Civitai Public API Reference
This document provides a concise reference for all Civitai public REST API v1 endpoints.

---

## GET /api/v1/creators
### Request Parameters

| Name | Type |
|------|------|
| limit | number |
| page | number |
| query | string |

### Response Fields

| Name | Type |
|------|------|
| username | string |
| modelCount | number |
| link | string |
| metadata.totalItems | string |
| metadata.currentPage | string |
| metadata.pageSize | string |
| metadata.totalPages | string |
| metadata.nextPage | string |
| metadata.prevPage | string |

---

## GET /api/v1/images

### Request Parameters

| Name | Type |
|------|------|
| limit | number |
| postId | number |
| modelId | number |
| modelVersionId | number |
| username | string |
| nsfw | boolean \| enum (None, Soft, Mature, X) |
| sort | enum (Most Reactions, Most Comments, Newest) |
| period | enum (AllTime, Year, Month, Week, Day) |
| page | number |

### Response Fields

| Name | Type |
|------|------|
| id | number |
| url | string |
| hash | string |
| width | number |
| height | number |
| nsfw | boolean |
| nsfwLevel | enum (None, Soft, Mature, X) |
| createdAt | date |
| postId | number |
| modelVersionIds | number[] |
| stats.cryCount | number |
| stats.laughCount | number |
| stats.likeCount | number |
| stats.heartCount | number |
| stats.commentCount | number |
| meta | object |
| username | string |
| metadata.nextCursor | number |
| metadata.currentPage | number |
| metadata.pageSize | number |
| metadata.nextPage | string |

---

## GET /api/v1/models

### Request Parameters

| Name | Type |
|------|------|
| limit | number |
| page | number |
| query | string |
| tag | string |
| username | string |
| types | enum[] (Checkpoint, TextualInversion, Hypernetwork, AestheticGradient, LORA, Controlnet, Poses) |
| sort | enum (Highest Rated, Most Downloaded, Newest) |
| period | enum (AllTime, Year, Month, Week, Day) |
| rating | number |
| favorites | boolean |
| hidden | boolean |
| primaryFileOnly | boolean |
| allowNoCredit | boolean |
| allowDerivatives | boolean |
| allowDifferentLicenses | boolean |
| allowCommercialUse | enum (None, Image, Rent, Sell) |
| nsfw | boolean |
| supportsGeneration | boolean |
| ids | number[] |
| baseModels | string[] |

### Response Fields

| Name | Type |
|------|------|
| id | number |
| name | string |
| description | string |
| type | enum (Checkpoint, TextualInversion, Hypernetwork, AestheticGradient, LORA, Controlnet, Poses) |
| nsfw | boolean |
| tags | string[] |
| mode | enum (Archived, TakenDown) \| null |
| creator.username | string |
| creator.image | string \| null |
| stats.downloadCount | number |
| stats.favoriteCount | number |
| stats.commentCount | number |
| stats.ratingCount | number |
| stats.rating | number |
| modelVersions.id | number |
| modelVersions.name | string |
| modelVersions.description | string |
| modelVersions.createdAt | Date |
| modelVersions.downloadUrl | string |
| modelVersions.trainedWords | string[] |
| modelVersions.files.sizeKb | number |
| modelVersions.files.pickleScanResult | string |
| modelVersions.files.virusScanResult | string |
| modelVersions.files.scannedAt | Date \| null |
| modelVersions.files.primary | boolean \| undefined |
| modelVersions.files.metadata.fp | enum (fp16, fp32) \| undefined |
| modelVersions.files.metadata.size | enum (full, pruned) \| undefined |
| modelVersions.files.metadata.format | enum (SafeTensor, PickleTensor, Other) \| undefined |
| modelVersions.images.id | string |
| modelVersions.images.url | string |
| modelVersions.images.nsfw | string |
| modelVersions.images.width | number |
| modelVersions.images.height | number |
| modelVersions.images.hash | string |
| modelVersions.images.meta | object \| null |
| modelVersions.stats.downloadCount | number |
| modelVersions.stats.ratingCount | number |
| modelVersions.stats.rating | number |
| metadata.totalItems | string |
| metadata.currentPage | string |
| metadata.pageSize | string |
| metadata.totalPages | string |
| metadata.nextPage | string |
| metadata.prevPage | string |

---

## GET /api/v1/models/:modelId

### Request Parameters

| Name | Type |
|------|------|
| modelId | number (path parameter) |

### Response Fields

| Name | Type |
|------|------|
| id | number |
| name | string |
| description | string |
| type | enum (Checkpoint, TextualInversion, Hypernetwork, AestheticGradient, LORA, Controlnet, Poses) |
| nsfw | boolean |
| tags | string[] |
| mode | enum (Archived, TakenDown) \| null |
| creator.username | string |
| creator.image | string \| null |
| modelVersions.id | number |
| modelVersions.name | string |
| modelVersions.description | string |
| modelVersions.createdAt | Date |
| modelVersions.downloadUrl | string |
| modelVersions.trainedWords | string[] |
| modelVersions.files.sizeKb | number |
| modelVersions.files.pickleScanResult | string |
| modelVersions.files.virusScanResult | string |
| modelVersions.files.scannedAt | Date \| null |
| modelVersions.files.metadata.fp | enum (fp16, fp32) \| undefined |
| modelVersions.files.metadata.size | enum (full, pruned) \| undefined |
| modelVersions.files.metadata.format | enum (SafeTensor, PickleTensor, Other) \| undefined |
| modelVersions.images.url | string |
| modelVersions.images.nsfw | string |
| modelVersions.images.width | number |
| modelVersions.images.height | number |
| modelVersions.images.hash | string |
| modelVersions.images.meta | object \| null |

---

## GET /api/v1/model-versions/:modelVersionId

### Request Parameters

| Name | Type |
|------|------|
| modelVersionId | number (path parameter) |

### Response Fields

| Name | Type |
|------|------|
| id | number |
| name | string |
| description | string |
| model.name | string |
| model.type | enum (Checkpoint, TextualInversion, Hypernetwork, AestheticGradient, LORA, Controlnet, Poses) |
| model.nsfw | boolean |
| model.poi | boolean |
| model.mode | enum (Archived, TakenDown) \| null |
| modelId | number |
| createdAt | Date |
| downloadUrl | string |
| trainedWords | string[] |
| files.sizeKb | number |
| files.pickleScanResult | string |
| files.virusScanResult | string |
| files.scannedAt | Date \| null |
| files.metadata.fp | enum (fp16, fp32) \| undefined |
| files.metadata.size | enum (full, pruned) \| undefined |
| files.metadata.format | enum (SafeTensor, PickleTensor, Other) \| undefined |
| stats.downloadCount | number |
| stats.ratingCount | number |
| stats.rating | number |
| images.url | string |
| images.nsfw | string |
| images.width | number |
| images.height | number |
| images.hash | string |
| images.meta | object \| null |

---

## GET /api/v1/model-versions/by-hash/:hash

### Request Parameters

| Name | Type |
|------|------|
| hash | string (path parameter) |

### Response Fields

Same as `/api/v1/model-versions/:modelVersionId`

**Supported hash algorithms:** AutoV1, AutoV2, SHA256, CRC32, Blake3

---

## GET /api/v1/tags

### Request Parameters

| Name | Type |
|------|------|
| limit | number |
| page | number |
| query | string |

### Response Fields

| Name | Type |
|------|------|
| name | string |
| modelCount | number |
| link | string |
| metadata.totalItems | string |
| metadata.currentPage | string |
| metadata.pageSize | string |
| metadata.totalPages | string |
| metadata.nextPage | string |
| metadata.prevPage | string |

---

## Authorization

All endpoints support optional authentication via:

1. **Authorization Header:** `Authorization: Bearer {api_key}`
2. **Query String:** `?token={api_key}`

Some features (favorites, hidden models) require authentication.
