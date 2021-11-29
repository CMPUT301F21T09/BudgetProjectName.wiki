Documentation for our follow request and following functionality 

This is how we have structured our code to handle follow requests and accessing data of users we are following. Each user will have a field called a social map. 

 ```  
HashMap<String, Integer> socialMap = key(user_id): value(0==incoming_request, 1==following, 2==incoming_request and following)
```

![Screen Shot 2021-11-29 at 12 13 22 AM](https://user-images.githubusercontent.com/37930535/143824006-fb380ef6-b40f-4438-8b56-da1966c695b3.png)

![Screen Shot 2021-11-29 at 12 16 09 AM](https://user-images.githubusercontent.com/37930535/143824108-f3b5a0db-bd4c-4e81-b755-629b39a7e0cd.png)

![Screen Shot 2021-11-29 at 12 16 17 AM](https://user-images.githubusercontent.com/37930535/143824124-5b94f620-4e71-49d8-935e-b1710c21d368.png)


