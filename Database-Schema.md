# Database Schema
### users

### posts
`user_id` references `users.id`
### post_images
`post_id` references `posts.id`
### comments
`user_id` references `users.id`
`post_id` references `posts.id`
### products
`user_id` references `users.id`
### product_images
`product_id` references `products.id`
### friends
`user_id` references `users.id`
`followed_user_id` references `users.id`
