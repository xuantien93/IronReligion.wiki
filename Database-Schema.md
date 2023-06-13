# Database Schema

<img width="1216" alt="Screenshot 2023-06-13 at 1 23 34 AM" src="https://github.com/xuantien93/IronReligion/assets/120427279/5cf7a917-21ff-4e9d-a28e-42a3eed669aa">



### users
### products


### enrollments
`client_id` references `users.id`
`trainer_id` references `trainers.id`
`inquiry_id` references `inquiries.id`
### inquiry
`client_id` references `users.id`
`trainer_id` references `trainers.id`
### memberships
`client_id` references `users.id`
`trainer_id` references `trainers.id`
### carts
`client_id` references `users.id`
`product_id` references `products.id`


