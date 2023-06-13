# Database Schema
<img width="1274" alt="Screenshot 2023-06-13 at 11 51 49 AM" src="https://github.com/xuantien93/IronReligion/assets/120427279/d7659fed-669a-4ac7-8395-3e2c0822c597">


### users
### products
### trainers


### workout
`user_id` references `users.id`
### workout_comments
`user_id` references `users.id`
`workout_id` references `workout.id`
### reviews
`product_id` references `products.id`
### carts
`user_id` references `users.id`
`product_id` references `products.id`
### schedules
`user_id` references `users.id`
`trainer_id` references `trainers.id`


