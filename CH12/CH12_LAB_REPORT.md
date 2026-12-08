

# Lab Report — Chapter 12: K-Nearest Neighbors

## Test Results

```
K Comparison:
k=1  -> dog
k=3  -> cat
k=15 -> dog

Before normalization: standard
After normalization: premium

Recommendation:
Predicted rating: 4.666666666666667
```

## Reflection Questions

1. **Explain k-nearest neighbors to someone who has never programmed.**

KNN works by looking at the closest examples to something new and using them to make a prediction. It's basically like saying you're similar to the people around you. If most of your nearest neighbors are cats, it predicts that you're a cat too.

2. **Two classmates pick k = 1 and k = 15 on the same data and get different answers. What is each one doing wrong, or right?**

With k = 1, you're only using one neighbor, so one bad example can give you the wrong answer. With k = 15, you're using too many neighbors, including ones that aren't even close. Both can be useful sometimes, but choosing a balanced k usually gives a better prediction.

3. **Chapter 12 says Netflix-style recommendations work this way. Describe how someone's viewing history becomes the "features."**

Someone's viewing history becomes features by turning their movie ratings and preferences into numbers. Netflix can compare those numbers with other users to find people with similar interests. Then it can recommend movies that those similar users liked.
