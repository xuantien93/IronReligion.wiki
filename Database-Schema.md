# Database Schema

<img width="1216" alt="Screenshot 2023-06-13 at 1 23 34 AM" src="https://github.com/xuantien93/IronReligion/assets/120427279/5cf7a917-21ff-4e9d-a28e-42a3eed669aa">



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
