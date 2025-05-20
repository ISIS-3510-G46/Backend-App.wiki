# 1. Value proposition of the app




# 2. Micro-optimizations

Based on the slides provided in bloque neon, we did micro-optimizations to reduce the CPU consume and check the status of threads, as well as, trying to optimize the memory consumption and/or leaks. For that matter, we used the android studio profiler with the "View Live Telemetry" and the "Find CPU Hotspots" tools, to record the status before and after the optimizations, and focusing on our main views of clothing posts, discover section, weather banner, etc, and more related to the main usage of the user.


### Initial benchmark:

### HomeView, FeaturedPosts and DetailedPostView:

![image](https://github.com/user-attachments/assets/80ce0490-9c86-4216-98fa-39550fd2354b)
![image](https://github.com/user-attachments/assets/f036e615-dd67-495b-9c5d-d4918fc1fe51)

### Weather Banner: 

![image](https://github.com/user-attachments/assets/bb154119-e6fa-4124-8d68-ed85fa7ed674)
![image](https://github.com/user-attachments/assets/9d3ff11f-6f3b-4c61-b7ca-d17a29024649)

## Discover screen:

![image](https://github.com/user-attachments/assets/44ab0f9a-c0e1-41dc-9f03-95b430955f21)
![image](https://github.com/user-attachments/assets/f1499840-bfd4-420f-8f38-b780ea976be5)



## Code micro-optimizations:
For this matter, we focused mainly on checking on processes, dispatchers, lifecycles and possible memory leaks or excessive usage on main activity, home view model, the main screen view and the featured products composable. Some changes are shown below:

### ``mainActivity.kt``

![image](https://github.com/user-attachments/assets/edc70228-83d2-4448-b63e-3a332bdba10e)
![image](https://github.com/user-attachments/assets/302ac1e6-19ca-46dc-959f-c3277f67fc36)

Here we added a delay to allow full loading before calling the firebase analytics logging, and also moved this piece to a different dispatcher IO.

![image](https://github.com/user-attachments/assets/e9780bfe-4598-4968-9649-6fc964f52772)

Here we added a handler to optimize the request permissions, that has to go in our mainActivity, but with this we ensure that we dont saturate the main thread, and also delay this function to when the process can handle it.

![image](https://github.com/user-attachments/assets/95499daf-655f-48a0-9782-019049979373)
![image](https://github.com/user-attachments/assets/fbe6d9e0-7848-462a-89dc-694c5ecc89d1)

We did here a micro-optimization by simplifying the assignation of the bundle to send to firebase, which is just a little bit easier on the CPU and also on memory assignation for this matter.


### ``HomeViewModel.kt``

![image](https://github.com/user-attachments/assets/765ad3f8-881b-48d6-8dbe-09282ce95137)
![image](https://github.com/user-attachments/assets/211771ee-419f-4a66-b7f4-dd20d5d4f821)

We did this minor correction here to avoid possible memory duplication of the featuredPosts values, which could result in avoiding bugs and possible just a little bit of efficency on the memory side.

![image](https://github.com/user-attachments/assets/cb90c9f1-51d7-4370-8991-d352d5a9f552)

Here we removed these emptyList() declarations, as it is a waste of memory and CPU to call this internal function, even if it is minor, just removing the function and leaving empty parenthesis did exactly the same job, as it is interpreted as an empty list already.

![image](https://github.com/user-attachments/assets/73e21c81-c9cf-46c1-9150-debdcacac348)
![image](https://github.com/user-attachments/assets/0b7f1dbc-49b9-4a52-a8d8-bfd8789f3e0d)

Here we optimized the main fetching of products for the featured posts, making use of a set, which helps us to retrieve faster this posts and filter them correctly, as we avoid getting duplicates, because the set just takes into account one element of each postId. Also the filter was simplified, to check faster just for any post that is not on that set.

### ```MainScreen.kt```
![image](https://github.com/user-attachments/assets/fe3df928-f8f2-47ed-b76c-72153a4f4ffe)
![image](https://github.com/user-attachments/assets/b2780b9b-3f9a-4a2a-8aa2-2bb697d23f5a)

We removed logs all along the application, to avoid the IO writing operations that could cost a bit in terms of memory and GPU, and taking into account these logs were used for development.

![image](https://github.com/user-attachments/assets/c45b836f-97b2-4f3b-bca3-f6c4c494851a)
![image](https://github.com/user-attachments/assets/f4498945-014b-46cf-8b08-51869f1ab573)

We corrected here a problem of the tracing to firebase analytics that could let it to not stop anywhere, so that could be a thread that could have kept running indefinetly, always awaiting and consuming valuable resources.

### ``FeaturedProducts.kt``
![image](https://github.com/user-attachments/assets/16f189bc-0e00-4ef7-a549-85e453df50aa)
![image](https://github.com/user-attachments/assets/70b6de99-c2d9-44c5-a220-4c8dcff545ee)

Added here a remember in this cache fetching, simply to avoid recomposition every time we enter the home view.

### ``PostViewModel.kt``

![image](https://github.com/user-attachments/assets/21c4e2f3-65da-43ad-940d-36c7ac3a5fe5)
![image](https://github.com/user-attachments/assets/9575d002-7046-4a8f-9639-437be5d6a924)

Here we used two different dispatchers, so for this matter we simplified this to just use one IO Dispatcher, which works just fine and helps alivate the CPU by creating one less thread.

![image](https://github.com/user-attachments/assets/61dc23f5-b6a8-41fb-afff-5cf04899fd32)
![image](https://github.com/user-attachments/assets/68fad59e-39d2-4aa5-8ab5-2aeb032a76d3)

Here we noticed this ``remember`` was always on product image, but the checking always of the if-statements always had to be done no matter what. So in order to have a better, more simplified, and efficient approach, we decided to implement the ``remember`` on the if-statement, so that this logic is not re-done every time we enter this view model. 

![image](https://github.com/user-attachments/assets/52098444-85ae-4877-8521-c5b7c70336bc)
![image](https://github.com/user-attachments/assets/5ffecaf5-ad86-4978-a238-2b872d4040d5)

Here and all across the app, we also checked for possible not used imports, which we just removed from the corresponding files, as it is a waste of memory to have the program check for those imports we did not used.

### ``PostRepository.kt``

![image](https://github.com/user-attachments/assets/06f20c45-2bd7-480a-8be9-1f2493007886)
![image](https://github.com/user-attachments/assets/1f669a48-6b22-4432-ba0d-524036581716)
![image](https://github.com/user-attachments/assets/427f15c0-956e-40aa-82f7-f7426981e597)

Here we noticed we had an auxiliary function that only one fetching function was using, but the rest could also benefit from it, reducing the logic of the program significatively and avoiding also those if-else and null statements we had previously which are CPU consuming.

### ``DiscoverScreen.kt``

![image](https://github.com/user-attachments/assets/f63c99ff-540e-4d1f-8158-9b3dad15aaca)
![image](https://github.com/user-attachments/assets/b9f58ff2-0c0f-4410-bb27-1a002a91edf4)

We tried the optimization of using the derivedStateOf because it helps avoiding unnecessary recompositions in Compose by tracking only relevant state changes, and adding a ``remember`` to the function in charge of filtering for the search of the discover function.

---

### Final benchmark results:

#### Home and Detailed Post views:

![image](https://github.com/user-attachments/assets/0a8e5469-3a53-45ae-aa80-395ab51d27be)
![image](https://github.com/user-attachments/assets/4681719e-da82-4169-ad8f-1a9bdf6e4ba6)

As its seen here, we reduced the peak CPU usage from 53,5% to 41,8, which is a significant reduce of CPU processes we managed to reduce or optimize. We can also see that the Default dispatch obtained 200% less thread usage than before the micro-optimizations.

Then, in terms of memory usage, we can also see a good reduction of memory consumption by the processes of our app, as it went from using a total of 174,3MB to 141,6MB which is a good reduction, mainly seen on the micro-optimizations of handling data types and storage types, however, the code is mainly the same thats why it did not reduce in that section.

#### Weather Banner view:

![image](https://github.com/user-attachments/assets/6fada7ad-8977-4c10-b083-cad19e513344)
![image](https://github.com/user-attachments/assets/5a58d1cf-04cf-4005-9d29-0bc27ecc3789)

In these views, we did notice a signitificant peak CPU usage reduction, that went from 72,3% to 66,2% after our micro-optimizations, which taking into account that this is a view located in home that has to actively fetch information from the backend and paint it every time the user enters it (because it changes according to the actual weather of the user location) it is a good reduction. We also noticed that we did not block the main thread, or let any thread hanging waiting for proccesses (yellow threads became green over time which is good). 
 

### Discover Screen:

![image](https://github.com/user-attachments/assets/0b926e39-494c-42b9-9f5e-614906ba84d0)
![image](https://github.com/user-attachments/assets/f13ef31e-7d51-4f7a-9064-b05cc22cacb2)

As we can analyze from the images, our micro-optimizations for this screen did next to nothing, just a 3% reduce on CPU usage, but it is still very high for normal behaviour, and in terms of memory, it even did increase, which resulted in very poor results.


# List of all functionalities and design details implemented for this sprint
