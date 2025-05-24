# Releases

|Repository   | Release   |
|---|---|
| [Analytics](https://github.com/ISIS-3510-G46/Analytics-App) | [Analytics Release](https://github.com/ISIS-3510-G46/Analytics-App/releases/tag/sprint-3) |  
| [Backend](https://github.com/ISIS-3510-G46/Backend-App)  | [Backend Release](https://github.com/ISIS-3510-G46/Backend-App/releases/tag/sprint-4)  | 
| [Kotlin](https://github.com/ISIS-3510-G46/Kotlin-App)  | [Kotlin Release](https://github.com/ISIS-3510-G46/Kotlin-App/releases/tag/sprint-4)  |


# 1. Value proposition of the app

Our used clothing app offers a modern, accessible solution to the challenges of sustainable fashion. By allowing users to easily list, browse, and purchase second hand clothing, we reduce waste and promote a circular economy. The app features intuitive navigation, robust filtering options (by color, size, price, category, and group), and a dynamic search system, enabling users to quickly find relevant items. A clean UI and internet availability checks ensure a smooth, responsive experience even under varied network conditions. With personalized product discovery and detailed post views, the platform makes both buying and selling great and trustworthy.

One of the standout features is our integrated chat system, which allows real-time communication between buyers and sellers. This helps in the building of trust and improves transaction success by letting users clarify questions about item conditions, sizes, delivery, or meet-up arrangements. Unlike typical listings platforms where uncertainty can discourage buyers, our chat reduces friction in the decision-making process and keeps conversations tied to specific posts for convenience and security. It adds a social layer that improves engagement and boosts buyer confidence.

The value of our platform is further enhanced through data-informed decisions. We collect user interaction data such as chat engagement frequency, user time activity, weather conditions based on user's location and top favorites item brands to answer key business questions—like which product types are in highest demand or how chat activity correlates with sales conversions. This allows us to optimize the user experience by tailoring recommendations, prioritizing users's conditions, and offering useful featured section to recent sellers. Over time, this data can also inform targeted promotions or alliances that allows us to collaborate with brands, in order to deliver a better user experience.

Our proposed revenue model is designed to scale without compromising user experience. We plan to monetize through a combination of commissions on successful transactions, data selling alliances, post boosts, and enhanced visibility in search results. We could also introduce ad placements related to sustainable brands or delivery services. These models ensure that casual users can still enjoy the app for free, while power users gain access to tools that enhance visibility and increase the possibility of sales. In short, our app offers a great, data-driven ecosystem that combines usability, trust, and sustainability.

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


## List of implemented features
1. Login feature with firebase authentication (Sprint 2)
2. Create account using email and password with firebase authentication (Sprint 2)
3. Reset password with firebase authentication (Sprint 2)
4. Home View; including search bar, bottom navigation bar, promotional banner and featured products. (Sprint 2)
5. Discover section; to view all products. (Sprint 2)
6. Filters for our discover section; for the user to sort and search for colors, sizes, genre, etc. (Sprint 2)
7. Weather integration (using OpenWeather API); to show the user certain clothes based on the current weather using his location dynamically. (Sprint 2)
8. Map view (using Google Maps API) to look for nearby used-clothing shops (following our brand purpose). (Sprint 2)
10. Creating a Post View using the camera of the device. (Sprint 2)
11. Post detail view. (Sprint 2-3)
12. Favorited posts view and functionality to add any post to favorites. (Sprint 3)
13. Shopping cart view and functionlity where the user can add any post to the cart or delete from there. (Sprint 3)
14. Display card in home view when new posts of the user's most favorite brand is posted. (Sprint 3)
15. Chat list view and chat with other users of posted clothes view. (Sprint 4)
16. Better detailed post-ui (Sprint 4)
17. Added query for posts of a specific user (Sprint 4)
18. Added user profile and configuration screen (Sprint 4)
19. Added 'my posts' screen (Sprint 4)

Other features:

a. FastAPI Backend integration with PostgreSQL database. 

b. PostgreSQL database deployed in Supabase. 

c. Storage system for post images integrated with AppWrite. 

d. Analytics pipeline in the analytics repo with processing and visualization in Microsoft's PowerBI. 


## Implemented BQs:

### Sprint 2:

- Type1: Which feature or section of our app has the highest latency or loading time? (Firebase performance)
- Type1: Which devices are most commonly used by our userbase? (Firebase analytics)
- Type4: Where are our users located currently? (Firebase analytics)
- Type2: Which are the most published brands and the average price of them? (Analytics-app -> Dashboard)
- Type2: How can a user look for a desired piece of clothing or specific characteristics? (PostgreSQL queries)
- Type2: How can a user look for a near shop for used clothing? (Maps API)

### Sprint 3:

1. What are the geographical locations where many users like a determined brand on a given time? (Nicolas Camargo)
* Answer would be: Those locations are X,Y, and Z (taken from users locations, into analytics to determine specific zones where more people have favorited each brand), for the given brand W, then we can sell this information to clothing companies or brands.
* This is a type 4 question, as we would benefit from selling this data to brands/stores (for example Nike) that want to know where a lot of users are interested in the brand.

2. What are the most common items people have in their shopping carts? (Jaime Torres)
* Answer would be: given a registry of the X shopping carts corresponding to Y users, we can rank the Z items in order of id commonality, getting therefore a list from most to least popular, that can be sold to advertisers.
* This is also a type 4 question, because the registration of an item in a shopping cart can correlate with a strong intent to buy, and therefore can result to be a pretty significant data point in predicting customer behavior in a way advertisers would be interested in, given this is an app that deals with fashion and clothing this is also data that can be sold to companies in the clothing scene (e.g. H&M, Zara, Nike).

3. What percentage of users apply at least one filter when searching for products? (Franklin Fernandez)
* Answer would be: from all the search sessions carried out by X weekly-active users, Y % of them apply at least one filter (size, colour, price range or brand). Knowing this figure lets us decide whether the filter drawer is discoverable enough:
if the percentage is low we can redesign the UI (default presets, contextual tips, quick chips);
if it is high we can invest in more advanced or combinable filters and promote them in the catalogue.
* This is a type 3 question, because it measures adoption of a specific functionality that directly impacts user experience and product-search efficiency rather than generating revenue to sell to third parties.

### Sprint 4:

1. Which time of the day is the best for posting taking into account user's active connections and engagement? (Nicolas Camargo)
* Answer would be: The time is XX:YY:ZZ (taken from amount of users posts at timestamp, and analytics dashboard in firebase to see all activity throught the day), then for a given collaboration or selling for a given brand W, we can sell this information to clothing companies or brands.
* This is a type 4 question, as we would benefit from selling this data to brands or publicity companies, to advertise in our app in the most used times of the day.

2. What are the posts i (the user) am responsible for posting? (Jaime Torres)
* Answer would be: Given a X set of posts, there exists a zero-or-higher Y subset, where there is a Z user ID related to the person who posted it. therefore, i can keep track of Y posts where i'm selling a clothing item of some sort.
* This is a type 2 question, since it is answered to the user in the 'my posts' view on their profile. They can benefit by keeping track of which items are currently posted in our app

3. What are the best clothing items to recommend via push notifications based on current weather conditions?
- Answer would be: given the current weather data (temperature X°C, condition Y) for a user's location, the system selects Z clothing items from our inventory that match those conditions. For example, if it's raining and cold, recommend waterproof jackets and warm layers; if it's sunny and hot, suggest light dresses and shorts. This creates personalized daily outfit suggestions sent as push notifications to keep users engaged and help them discover relevant products.
- This is a type 2 question, because it provides direct value to users by offering personalized, weather-appropriate clothing recommendations that enhance their shopping experience and help them make better purchasing decisions.




## Eventual connectivity strategies
1. Always online using generic fallback when no internet is available - for almost all of our views.
2. Always offline using other generic fallback when no data is available - for our favorites and shopping cart views.
3. Offline first with cache then network using generic fallback if no data and no internet is available - for posts images and recent products section in home view.

## Local storage strategies
1. Multiple structures that depend on user-specific data, like the shopping cart and favorites, are stored on-device. This is a strategy that allows us to fetch the database less times overall. We use Kotlin's Room feature for the sake of making all of this easier on our side
2. We implement a single local database for the entire application, this means that multiple pieces of information are stored in different tables but the database is technically the same. This means that we won't have as much overhead as we would if our implementations were separate for each part of our system. Athough this means there is some amount of concern regarding a single point of failure, these are data structures that aren't exactly sensitive, so we are okay with it for now.
3. We contact local storage through multi-threading, meaning queries to this database shouldn't be a blocking action on the main thread, and allows us to optimize local storage usage query times in a more efficient manner.

## Multi-threading strategies
1. Use of coroutines, for delegating certain tasks to other threads (such as data fetching, writing operations, assigning values, etc).
2. Coroutines use in the context of each view model by implementing them with the "withContext", "lifecycleScope" and "viewModelScope" to have these new threads running only in the life cycle of the viewmodel and ended when the viewModel is no longer in view.
3. Use of dispatchers in the context of each coroutine started (IO dispatchers for optimized writing/reading data, Default for more intense cpu operations and Main for value assigning and panting in the UI views).

## Caching strategies
1. LRU cache for "recently added" section
		we use a lightweight memory cache(a singleton) that stores only the lastes 6 items. this allow fast rendering of the highlighted section and short-term offline access. When new data arrives, the old one is automatically replaced
2. Coil image cache
		We use coil for the image caching, in particular because in comparison with glide, this feel more lightweight and natural with kotlin. Additionally excluding the fact that coil automatically manage the cache image, but limited for 20% of total ram for the app, this allow us to implement placeholder images for create a better user experience.

# Ethics video (ethical, environmental and social)

https://youtu.be/Tj6F0k9ig-c
... 


