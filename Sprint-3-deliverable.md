# Repositories for all Apps
|Repository   | Release   |
|---|---|
| [Analytics](https://github.com/ISIS-3510-G46/Analytics-App) | [Analytics Release](https://github.com/ISIS-3510-G46/Analytics-App/releases/tag/sprint-3) |  
| [Backend](https://github.com/ISIS-3510-G46/Backend-App)  | [Backend Release](https://github.com/ISIS-3510-G46/Backend-App/releases/tag/sprint-3)  | 
| [Kotlin](https://github.com/ISIS-3510-G46/Kotlin-App)  | [Kotlin Release](https://github.com/ISIS-3510-G46/Kotlin-App/releases/tag/sprint-3)  |

# Eventual connectivity solutions, strategies & scenarios
For the eventual connectivity strategies we made use of enabling very few offline experiences for the user by using local storage in Room and temporal cache in ram. Taking this into account, **most of our views follow a always online strategy** as we need to retrieve posts for the user (taking as inspiration the design of MercadoLibre), that is why for all our views we have implemented a message that notifies the user the lack of internet connection (if there is no internet network or mobile data detected) as we see this is the most convient for our app case.

However, making use of local storage in Room we have also implemented the strategy of **"Always offline"** by retrieving the information of favorited posts for the shopping cart, as well as the information of sved posts in the shopping cart, so these two views only use the data saved locally.

In contrast, we use the strategy of "**Offline first"** in all our app for retrieving the images from cache with the use of the coil library, so that we reduce the number of requests to api and offer a faster experience for the user. In addition to this, we also decided to implement this same strategy for our "Recent posts feature" in our home view, as these are only 6 posts which is beneficial so that we first consult cache for retrieving these posts from cache first and if there is **pull (on user demand)** the data is retrieved from the API backend using network.

So in detail, we considered all possible scenarios for each view where the internet could fail in mid-app use, or before use by the user, to display either the cached or local storage data saved information (only in favorites, shopping cart and featured posts in home view) or display to the user our generic fallback message notifying the user the lack of internet.

These diagrams can resume this strategies in detail:

### Our generic fallback strategy 
![image](https://github.com/user-attachments/assets/0c1fc72c-cfb3-4fe0-b835-c0388cac2354)
Notifies the user about lack of internet for all our views, except the shopping cart, featured posts or favorited posts which are only retrieved by local storage.

### Cache then network for our featured products section in home view
![image](https://github.com/user-attachments/assets/475e39df-a6ca-4b42-97c7-132c27406af3)
Retrieves first from cache in ram the saved images and information of these six posts, if not retrieves from network, if there is no internet connection and no cached data the generic fallback strategy is called in.

### Cache then network for all our posts images
![image](https://github.com/user-attachments/assets/5e8b119e-39b5-49b4-a543-c1ec91102c7b)
For all our images in app retrieve first from cache if not then from network. If there is no internet connection and no cached data the generic fallback strategy is called in.


### Only from local storage (Always offline)
![image](https://github.com/user-attachments/assets/753f9cfb-5406-4c0d-96ce-851338f281c5)
We use this strategy only for the favorited posts by user and the shopping cart, which both are stored only locally in Room (SQLite).


## Connectivity Scenarios

<img src="https://github.com/user-attachments/assets/58944ace-ea3e-4e6b-a07f-4f1a27163026" width="700" />
<img src="https://github.com/user-attachments/assets/cc60e76a-21e0-4851-8364-9f10614d3376" width="700" />
<img src="https://github.com/user-attachments/assets/aa8762db-eb11-4ab7-8735-d7d17ad3b6e7" width="700" />
<img src="https://github.com/user-attachments/assets/c62a2805-1670-4279-a19a-66856a8929ab" width="700" />
<img src="https://github.com/user-attachments/assets/2d6c7447-2bec-4244-95c1-eb2bb24a7999" width="700" />
<img src="https://github.com/user-attachments/assets/7584c9cb-79ad-4b24-84f2-9364f21b786a" width="700" />
<img src="https://github.com/user-attachments/assets/793ece9d-0675-47ef-a8ee-1b3f95b479d6" width="700" />



## Eventual connectivity diagrams
![image](https://github.com/user-attachments/assets/31937cc5-2ac9-48c1-a006-d520c546eaf3)
![image](https://github.com/user-attachments/assets/1afe2144-ba24-4f9c-b055-0f4ff522b45a)





# Functionalities and design details implemented for this sprint

## List of implemented features
1. Login feature with firebase authentication
2. Create account using email and password with firebase authentication
3. Reset password with firebase authentication
4. Home View; including search bar, bottom navigation bar, promotional banner and featured products.
5. Discover section; to view all products.
6. Filters for our discover section; for the user to sort and search for colors, sizes, genre, etc.
7. Weather integration (using OpenWeather API); to show the user certain clothes based on the current weather using his location dynamically.
8. Map view (using Google Maps API) to look for nearby used-clothing shops (following our brand purpose).
10. Creating a Post View using the camera of the device.
11. Post detail view.
12. Favorited posts view and functionality to add any post to favorites.
13. Shopping cart view and functionlity where the user can add any post to the cart or delete from there.
14. Display card in home view when new posts of the user's most favorite brand is posted.

Other features:

a. FastAPI Backend integration with PostgreSQL database. 

b. PostgreSQL database deployed in Supabase. 

c. Storage system for post images integrated with AppWrite. 

d. Analytics pipeline in the analytics repo with processing and visualization in Microsoft's PowerBI. 


## BQs for this sprint
1. What are the geographical locations where many users like a determined brand on a given time? (Nicolas Camargo)
* Answer would be: Those locations are X,Y, and Z (taken from users locations, into analytics to determine specific zones where more people have favorited each brand), for the given brand W, then we can sell this information to clothing companies or brands.
* This is a type 4 question, as we would benefit from selling this data to brands/stores (for example Nike) that want to know where a lot of users are interested in the brand.

2. What are the most common items people have in their shopping carts? (Jaime Torres)
* Answer would be: given a registry of the X shopping carts corresponding to Y users, we can rank the Z items in order of id commonality, getting therefore a list from most to least popular, that can be sold to advertisers.
* This is also a type 4 question, because the registration of an item in a shopping cart can correlate with a strong intent to buy, and therefore can result to be a pretty significant data point in predicting customer behavior in a way advertisers would be interested in, given this is an app that deals with fashion and clothing this is also data that can be sold to companies in the clothing scene (e.g. H&M, Zara, Nike).

What percentage of users apply at least one filter when searching for products? (Franklin Fernandez)
Answer would be: from all the search sessions carried out by X weekly-active users, Y % of them apply at least one filter (size, colour, price range or brand). Knowing this figure lets us decide whether the filter drawer is discoverable enough:
if the percentage is low we can redesign the UI (default presets, contextual tips, quick chips);
if it is high we can invest in more advanced or combinable filters and promote them in the catalogue.
This is a type 3 question, because it measures adoption of a specific functionality that directly impacts user experience and product-search efficiency rather than generating revenue to sell to third parties.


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
[Ethics video](https://youtu.be/z8hqPjkKUqQ)

