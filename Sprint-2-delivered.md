# Business Questions
For the purpose of this deliverable we had to correct and remake some of our business questions. Also in order to implement them in the pipeline we had to take into account the views made for this delivery (which were not the entire app), so the business questions comply with this.

Implemented BQs:
- Type1: Which feature or section of our app has the highest latency or loading time? (Firebase performance)
- Type1: Which devices are most commonly used by our userbase? (Firebase analytics)
- Type4: Where are our users located currently? (Firebase analytics)
- Type2: Which are the most published brands and the average price of them? (Analytics-app -> Dashboard)
- Type2: How can a user look for a desired piece of clothing or specific characteristics? (PostgreSQL queries)
- Type2: How can a user look for a near shop for used clothing? (Maps API)




# Analytics pipeline
![MOVILES-Analytics pipeline](https://github.com/user-attachments/assets/1f14edeb-eb1f-4882-9195-09803c7285a7)



# Architectural design
![MOVILES-Arquitectura](https://github.com/user-attachments/assets/3e8369fc-d5da-413f-940e-369562547de5)



# List of implemented features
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

Other features:

a. FastAPI Backend integration with PostgreSQL database.

b. PostgreSQL database deployed in Supabase.

c. Analytics pipeline in the analytics repo with processing and visualization in Microsoft's PowerBI.



# Ethics video
https://youtu.be/LIGQR43fj9c

