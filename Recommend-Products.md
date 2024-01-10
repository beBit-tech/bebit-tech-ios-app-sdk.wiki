
### 1. Make a request

Using `OSGRecommendRequest` to make a request:

##### swift

```swift
let request = OSGRecommendRequest(.alsoBought, quantity: 2)
```

##### Properties

| Property            | Type      | Description                                                                             |
| ------------------- | --------- | --------------------------------------------------------------------------------------- |
| type                | Enum      | The type of recommendation. Has types: `userItemEmbedding`, `alsoBought`, `alsoViewed`. |
| quantity            | Int       | The number of recommendations to return. Max value is 30.                               |
| productIds          | [String]? | The product ids to get recommendations for. Max count is 10.                            |
| productTags         | [String]? | The product tags to get recommendations for.                                            |
| productCategories   | [String]? | The product categories to get recommendations for.                                      |
| excludedProductIds  | [String]? | The product ids to exclude from recommendations. Max count is 10.                       |
| excludedProductTags | [String]? | The product tags to exclude from recommendations.                                       |

### 2. Send the request

To send the request and fetch recommended products, you can use the `fetchRecommendProduct` method in `OmniSegment` with different approaches:

##### Using `Completion Handler`

```swift
OmniSegment.fetchRecommendProduct(recommendRequest) { products in
    ...
}
```

##### Using `Combine` framework

```swift
OmniSegment.fetchRecommendProduct(request)
    .sink(receiveValue: { products in
        ...
    })
    .store(in: &cancellables)
```

##### Using `Concurrency` framework

```swift
let products = await OmniSegment.fetchRecommendProduct(request)
```

### 3. Process the recommended products

The recommended products are returned as an array of `OSGRecommendProduct` objects. You can use the `OSGRecommendProduct` object to get the product information.

##### Properties

| Property         | Type                 | Description                    |
| ---------------- | -------------------- | ------------------------------ |
| id               | String               | The product id.                |
| name             | String               | The product name.              |
| price            | String               | The product price.             |
| urlString        | String               | The product url sting.         |
| imageUrlString   | String               | The product image url string.  |
| additionalImages | [OSGAdditionalImage] | The product additional photos. |
| specialPrice     | String?              | The product special price.     |

##### OSGAdditionalImage

| Property  | Type   | Description           |
| --------- | ------ | --------------------- |
| name      | String | The image name.       |
| urlString | String | The image url string. |