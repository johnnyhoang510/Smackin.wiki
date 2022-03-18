## Frontend Routes
+ `/`
  + `Homepage`
+ `/login`
  + `LoginForm`
+ `/signup`
  + `SessionForm`

+ `/profile`
  + `UserReviewsIndex`
    + `UserReviewsIndexItem`

+ `/businesses`
    + `BusinessIndex`
      + `BusinessIndexItem`
      + `Map`

+ `/businesses/:id`
  + `BusinessComponent`
    + `Location`
      + `Map`
      + `Hours`
    + `ReviewsIndex`
      + `ReviewsIndexItem`

+ `/businesses/:business_id/reviews/new`
  + `ReviewForm`

+ `/reviews/:review_id`
  + `ShowReviewForm`

+ `/reviews/:review_id/edit`
  + `EditReviewForm`