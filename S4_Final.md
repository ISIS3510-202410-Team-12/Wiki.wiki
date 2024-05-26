# UniSchedule Value Proposition

## Problem Addressed

UniSchedule tackles the complex and often stressful task of schedule coordination for university students. Traditional methods of managing schedules and arranging meetings are time-consuming and inefficient, particularly when juggling multiple commitments and platforms. Additionally, privacy and data security concerns complicate the management of personal information and schedules. UniSchedule aims to provide a unified, secure, and efficient solution to streamline time management and enhance collaboration without compromising user privacy.

## Simplifying Complex Schedule Coordination

UniSchedule addresses the inherent complexity and inconvenience faced by university students in managing their schedules and coordinating meetings. By integrating diverse functionalities into a single, user-friendly platform, UniSchedule simplifies the process of finding common availability and setting up meetings, thereby saving users significant time and effort. The app's design ensures that it can operate seamlessly even during connectivity issues, enhancing reliability and user trust.

## Enhancing Productivity and Time Management

UniSchedule significantly boosts productivity by providing timely notifications and smart recommendations. Users can stay organized, prioritize tasks effectively, and avoid missing important events, all of which contribute to a more productive and stress-free daily routine. The ability to create and manage events offline ensures that users are not hindered by connectivity problems, allowing them to maintain control over their schedules at all times.

## Ensuring Security and Privacy

The app prioritizes user security and privacy through robust authentication mechanisms, including biometric authentication. This reassures users that their personal data and schedule information are safe, fostering trust in the application. Secure access controls further ensure that user information remains private, addressing a major concern for users who are increasingly aware of data privacy issues.

## Providing Reliable Offline Functionality

UniSchedule's ability to function effectively offline by utilizing local storage ensures that users have access to crucial information even without an internet connection. This reliability is particularly valuable for students who may frequently move between different network environments. The app's offline capabilities mean users can rely on UniSchedule for uninterrupted access to their schedules and important data, enhancing its utility and user satisfaction.

## Enabling Continuous Improvement through Feedback

The integration of user feedback mechanisms allows UniSchedule to continuously evolve based on user input. This commitment to improvement ensures that the app remains relevant and meets the evolving needs of its users. By actively seeking and incorporating feedback, UniSchedule can refine its features and enhance the overall user experience, leading to higher user satisfaction and retention.

## Generating Sustainable Revenue

UniSchedule employs a balanced approach to revenue generation through in-app advertising and data monetization. Non-intrusive banner ads provide a steady revenue stream without significantly disrupting the user experience. Additionally, offering a paid, ad-free version caters to users who prefer an uninterrupted experience. Data monetization leverages anonymized user data to provide valuable insights to third parties, creating additional revenue opportunities while maintaining user privacy.

## Delivering Personalized Recommendations

By leveraging smart algorithms and data from the AvailableSpaces service, UniSchedule offers personalized meeting place recommendations. This feature enhances the user experience by providing convenient and relevant suggestions, making the process of organizing meetings more efficient and tailored to user preferences.

## Ensuring Clear Communication and User Awareness

UniSchedule enhances user experience by providing clear communication about connectivity status and feature availability. Real-time indicators and notifications keep users informed about their internet connection status and any impact on app functionality, preventing confusion and ensuring transparency.

## The App you were waiting for!

UniSchedule's value proposition lies in its ability to simplify schedule management, enhance productivity, ensure security, provide reliable offline functionality, continuously improve through feedback, generate sustainable revenue, deliver personalized recommendations, and maintain clear communication. By addressing the key pain points of university students and offering a comprehensive, reliable, and user-friendly solution, UniSchedule positions itself as an essential tool for effective time management and coordination. This holistic approach not only meets the immediate needs of users but also fosters long-term engagement and trust in the app.

# Micro-Optimization Strategies

## GPU Rendering Analysis

https://github.com/ISIS3510-202410-Team-13/Wiki/assets/78111224/f4e8861f-37ad-4c89-ba34-8c011212303f

### Login Process

During the initial login process, a notable increase in frame time was observed, particularly in the UI thread. This surge is attributed to the heavy computations and data loading necessary for authentication and setting up the user environment. The UI thread experienced significant activity as it processed the login credentials and initialized the user's session. Despite the initial spike, the system demonstrated efficient handling of these tasks, stabilizing quickly. This indicates that while the login process is resource-intensive, the current implementation manages it effectively without prolonged performance degradation.

### Event Creation and Recommendation Tool

When creating events, another significant rise in frame time was recorded. The increased activity in the UI thread during this period is aligned with the complexity of rendering new event forms and updating the calendar view. The recommendation tool for places also caused noticeable spikes in frame time. This tool performs intensive computations to filter and suggest suitable locations, resulting in temporary performance hits. These spikes, although momentary, highlight the computational demands of the recommendation algorithm and suggest that optimization in this area could lead to a smoother user experience.

### Filtering Friends and Groups

The actions of filtering friends and groups showed increased frame times and occasional jank, indicating that these operations are adding substantial load to the system. The analysis revealed that this was further exacerbated by oversized images in the home and calendar tabs, which significantly added to the rendering load. These oversized images caused additional strain on the UI thread, leading to frame drops and an overall decrease in responsiveness. Optimizing image sizes and implementing better image loading strategies could mitigate these issues and improve the performance during filtering operations.


The performance analysis identified key areas where the application can be optimized to enhance user experience. The initial login process, while resource-intensive, stabilizes quickly and efficiently. However, event creation and the recommendation tool for places present opportunities for optimization due to their high computational demands. Additionally, filtering friends and groups, combined with the presence of oversized images, further impacts performance. Addressing these issues through optimization strategies will result in a more responsive and user-friendly application. Implementing these changes will not only improve performance but also increase user satisfaction and engagement.

### Oversized Images Analysis

<img src="https://github.com/ISIS3510-202410-Team-13/Wiki/assets/78111224/c3184f57-3d05-4400-89e0-54afd8fe23ae" width="325">
<img src="https://github.com/ISIS3510-202410-Team-13/Wiki/assets/78111224/e935beb8-6c52-48e4-adfe-4a5597aab4f2" width="325">

We observe issues with GPU rendering upon entering the calendar and home section. Specifically, the most significant problem occurs when attempting to render the main image of the view. Upon entering the detail and using the profiling tool that highlights and flips images occupying substantial space, we can see that this main image is indeed causing the issue. This could be resolved by reducing the resolution of the image, as its size ensures that the reduction in quality will not be noticeable. This adjustment would decrease the load on the GPU and enhance the overall performance.

## Overdrawing Analysis

https://github.com/ISIS3510-202410-Team-13/Wiki/assets/69651671/e7fffceb-481b-456f-91c1-ebc92a986601


In the "UniSchedule" app, it was observed that there is no overdraw as the Android debug tool paints everything blue, except during interactions external to the application such as when the keyboard is deployed for typing.

Regarding repainting, generally, the app does not exhibit excessive repainting. However, in sections where text fields are written into or when the date and time of an event are changed, some repainting of those sections occurs. The most significant problem was detected during the creation of events when adding participants and labels, as it caused repainting of a large portion of the event creation form.

This minimal overdraw indicates efficient UI layering and resource usage, a positive aspect for the "UniSchedule" app. On the other hand, the repainting observed in specific interactions could impact user experience and performance. The excessive repainting during event creation suggests potential inefficiencies in how state changes are managed within the form. Optimizing these interactions could improve the overall performance and responsiveness of the application.

## Memory Management Analysis


https://github.com/ISIS3510-202410-Team-13/Wiki/assets/78111224/a277cdf8-7f85-4270-bda2-e681afb7c497


### Login Process

During the initial login process, a significant number of instances were created, particularly for classes related to UI rendering and data handling. Notably, the `Frame` and `_Node` classes exhibited high instance counts and memory usage, which is expected due to the intensive operations required for setting up the user interface and loading user data. Despite the temporary increase in memory usage, these instances were effectively managed, with a substantial portion allocated in the new space, indicating efficient garbage collection. However, there were isolated instances of memory leaks associated with the `Frame` class that need addressing to prevent long-term performance degradation.

### Event Creation and Recommendation Tool

Creating events and using the recommendation tool for places also resulted in notable memory usage spikes. Classes such as `_$GroupModel` and `_$FriendModel`, which are involved in managing event data and recommendations, showed increased instances and memory allocation. The memory data indicates that these objects are predominantly allocated in the new space, with minimal promotion to the old space, suggesting efficient short-term memory usage. Nevertheless, the high instance counts and sizes highlight potential areas for optimization. For example, refactoring these classes to reduce object creation overhead or employing object pooling techniques could significantly enhance memory efficiency.

### Filtering Friends and Groups

Filtering friends and groups revealed increased memory allocation, particularly for classes handling UI components and data models. The `EqualUnmodifiableListView` class showed a significant number of instances, reflecting the demand for managing filtered lists. Additionally, memory fragmentation issues were detected, leading to increased garbage collection overhead. To mitigate this, implementing more efficient data structures and algorithms for filtering operations is recommended. This will not only reduce memory usage but also enhance the application's responsiveness during intensive filtering tasks.


![image](https://github.com/ISIS3510-202410-Team-13/Wiki/assets/78111224/c99a095c-be25-4881-a8a6-d499358eb6c6)

Overall, the memory management analysis identified key areas for optimization to improve the application's performance and stability. While the initial login process and short-term memory usage during event creation and recommendations are managed efficiently, there are opportunities to optimize object creation and reuse. Addressing memory leaks, optimizing data structures for filtering operations, and reducing memory fragmentation will further enhance the application's responsiveness and user experience. Implementing these optimizations will lead to better memory management, reduced latency, and increased user satisfaction.

# Features Delivered

## Sprint 2

1. **Biometrical Authentication**

This functionality utilizes at least one sensor in the phone, such as fingerprint or facial recognition technology, to authenticate users. Biometric authentication offers a secure and convenient way for users to access the application without the need for traditional password-based authentication.

**Related:** [Flutter#22](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/22) - [Kotlin#10](https://github.com/ISIS3510-202410-Team-13/Kotlin/pull/10)

https://github.com/ISIS3510-202410-Team-13/Wiki/assets/68788933/1682bc3b-ebc0-437f-9034-4a16484f0ee6

2. **Event Notification**

This functionality provides users with notifications about upcoming events or important updates within the application. Users receive timely alerts and reminders, ensuring they stay informed about their schedules and any relevant changes or additions.

**Related:** [Flutter#32](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/32) - [Flutter#29](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/29) - [Kotlin#14](https://github.com/ISIS3510-202410-Team-13/Kotlin/pull/14)

https://github.com/ISIS3510-202410-Team-13/Wiki/assets/68788933/108ae367-b448-4c01-8d5d-cc52cb8fa1cb

3. **Meeting Place Recommendation**

This functionality utilizes the AvailableSpaces service provided by our backend to recommend suitable meeting places based on user preferences and availability. The AvailableSpaces service retrieves information about available spaces within specified time frames and days of the week at the campus of Universidad de los Andes. By integrating our mobile frontend with this external data source, our application can leverage smart algorithms to generate personalized recommendations that optimize convenience and accessibility for user meetings. The service implementation and detailed documentation is available at the [Backend Services](https://github.com/ISIS3510-202410-Team-13/Backend) repository.


**Related:** [Flutter#34](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/34) - [Flutter#26](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/26) - [Backend#2](https://github.com/ISIS3510-202410-Team-13/Backend/pull/2)

https://github.com/ISIS3510-202410-Team-13/Wiki/assets/68788933/b256b583-d4bf-4137-b5c1-8fc6e7f828d4


4. **User Feedback**

This functionality allows users to provide feedback on a crucial aspect of the application: the available spaces recommendation system. User feedback is essential for continuous improvement, helping the development team identify areas for enhancement and prioritize future updates to enhance the user experience.

**Related:** [Flutter#36](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/36)

https://github.com/ISIS3510-202410-Team-13/Wiki/assets/68788933/7e9d607a-3311-474b-855a-cd9de51a81e1


## Sprint 3

1. **Connectivity status**

This feature checks and displays the internet connection status of the device. Users can see whether they are connected to the internet . This is particularly useful in a mobile application where connectivity may frequently change due to location or network shifts.

**Related:** [Flutter#121](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/121) 

https://github.com/ISIS3510-202410-Team-13/Flutter/assets/78111224/da1154ba-67cb-4a2f-8059-30b0fd8b2bdf


2. **Functional Search Bars**

This feature implements functional search bars across friends and groups sections of the application, allowing users to perform quick and efficient searches. These search bars are capable of filtering results in real-time based on the entered text, improving the navigation and accessibility of information.

**Related:** [Flutter#82](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/82) 

https://github.com/ISIS3510-202410-Team-13/Flutter/assets/78111224/f2b92da5-f3dd-4340-b58c-4f48d7a90b56

3. **User sign-up and sign-in w/ credentials**

This functionality allows users to sign up and log in using credentials such as email and password. This ensures that access to the application is secure and user information remains private and safe. Additionally, it facilitates the customization and storage of user data.

**Related:** [Flutter#103](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/103) 


https://github.com/ISIS3510-202410-Team-13/Flutter/assets/68788933/23a68ba6-7425-416d-83cd-893fde82db9a


https://github.com/ISIS3510-202410-Team-13/Flutter/assets/68788933/2e1fae5b-775d-4e99-9cab-6fa1694082e5


4. **Create/render personal events**

This functionality enables users to create personal events that can be visualized on the calendar [age.Users can manage their events by setting details such as date, time, and description, making it easier to organize their activities and commitments.


**Related:** [Flutter#97](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/97) -  [Flutter#106](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/106) 


https://github.com/ISIS3510-202410-Team-13/Flutter/assets/78111224/5c9c736f-f905-42ea-a707-3d7d3f8c7a41


## Sprint 4

1. **Group Creation**

This functionality allows users to create groups by specifying details such as the group name, members, and a representative color. This makes it easier to organize activities and commitments, as users can effectively visualize and manage their groups on the calendar.

**Related:** [Flutter#148](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/148) - [Flutter#134](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/134)

https://github.com/ISIS3510-202410-Team-13/Flutter/assets/69651671/7ae3d425-a2ed-47f3-ae5d-1c6d9fedae1a

2. **Notification broadcasting** 

This functionality enables users to receive notifications about external events such as updates and news of the Unischedule App. This feature keeps users informed and connected with the latest developments relevant to their interests and activities.

**Related:** [Flutter#142](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/142) - [Flutter#133](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/133)

https://github.com/ISIS3510-202410-Team-13/Flutter/assets/69651671/c2c3ce6c-da7c-464f-925e-c8df901bb2bc

3. **Peer-to-peer Chat**

This new feature enables seamless communication between users within the UniSchedule app. Users can exchange messages in real-time, facilitating instant communication and quick decision-making. Leveraging Firebase Firestore integration, chat messages are securely stored, ensuring reliability and data integrity.

**Related** [Flutter#152](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/152) - [Flutter#153](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/153) - [Flutter#154](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/154)

https://github.com/ISIS3510-202410-Team-13/Wiki/assets/68788933/2c588a1f-3e14-4677-8a13-01b57e818661

# Business Questions (BQs)

> We have re-numbered the BQs according to the final Analytics Dashboard. Some were also slightly modified to reflect the things we learned in the process, including which insights would be the most relevant to learn from our users!

> We mark with * the BQs that we classified as Type 5, which means that they can belong to more than one category.

## Type 1 (Crashlytics and Telemetry)

- (Sprint 2) **BQ 1.1**: What are the most reported bugs in UniSchedule?
- (Sprint 3) **BQ 1.2**: Which manufacturers report the most amount of bugs?
- (Sprint 3) **BQ 1.3**: Which Operative Systems report the most amount of bugs?
- (Sprint 3) **BQ 1.4**: Which device models report the most amount of bugs?
- (Sprint 4) **BQ 1.5**: Which versions of UniSchedule app report the most bugs?
- (Sprint 4) **BQ 1.6**: What is the trend behind the amount of bugs reported during the last week?

## Type 2 (User Experience)

- (Sprint 2) **BQ 2.1**: Which university majors spend the most time per scheduled meeting? _* (Also Type 4)_
- (Sprint 2) **BQ 2.2**: At which times and days of the week do users schedule the most meetings? _* (Also Type 4)_
- (Sprint 2) **BQ 2.3**: Which user type scheduled the most amount of meetings in the last week?
- (Sprint 2) **BQ 2.4**: Which university buildings ranked the best during last week meetings? _* (Also Type 4)_
- (Sprint 2) **BQ 2.5**: What is the average availability score per building during the last week?
- (Sprint 2) **BQ 2.6**: What is the distribution of user-provided ratings within the app?
- (Sprint 3) **BQ 2.7**: What is the average satisfaction of each type of user?
- (Sprint 3) **BQ 2.8**: How has the user satisfaction score changed over time?
- (Sprint 3) **BQ 2.9**: How do users rate the place recommendations service?
- (Sprint 4) **BQ 2.10**: Which on-campus buildings did users rate the best for available spaces? _* (Also Type 4)_

## Type 3 (Feature Usage)

- (Sprint 3) **BQ 3.1**: Which cities do users log-in from the most? _* (Also Type 4)_
- (Sprint 3) **BQ 3.2**: How many unique users have we reached so far? _* (Also Type 4)_
- (Sprint 4) **BQ 3.3**: What is the average number of days that users have been using the app? _* (Also Type 4)_
- (Sprint 4) **BQ 3.4**: How many user events have we captured within the app over time? _* (Also Type 4)_

## Type 4 (Monetization)

- (Sprint 2) **BQ 4.1**: How much time do users spent in UniSchedule per session? _* (Also Type 3)_
- (Sprint 2) **BQ 4.2**: Which views do users spent the most time in? _* (Also Type 3)_
- (Sprint 3) **BQ 4.3**: What is the trend behind the average duration per session in the last month? _* (Also Type 3)_
- (Sprint 4) **BQ 4.4**: What is change in the distribution of visited pages within the last month? _* (Also Type 3)_

# Implemented Eventual Connectivity Strategies

> Check out the strategies we implemented in previous sprints [here](https://github.com/ISIS3510-202410-Team-13/Wiki/wiki/S3_Final#eventual-connectivity-scenarios)!

Our eventual connectivity strategies in Sprint 4 include several key components to ensure a seamless user experience, even in offline scenarios:

* **Notification Handling**: When the device is offline, a special connectivity notification is displayed at the top of the notification list, informing the user about the lack of internet connection and its potential impact on missing new notifications. This is implemented through the `ConnectivityNotification` class and integrated within the notifications view.

* **Chat Handling**: When the device is offline, a special connectivity notification is displayed at the top of the Chat list, informing the user about the lack of internet connection and its potential impact on missing new messages. Unsent messages are saved in a queue and will be sent as soon as internet connection becomes available again.

* **Group Creation**: In the group creation functionality, we now preemptively check the internet connection before allowing the user to proceed with creating a group. If there is no internet connection, the option to create a group is disabled. Additionally, the button undergoes a visual transformation—changing its color and text—to clearly indicate to the user that group creation requires an internet connection. This preemptive check is crucial as creating a group involves multiple database operations that could impact several users, thereby necessitating reliable connectivity to ensure data consistency and prevent potential conflicts.

* **Local Storage for Notifications**: Notifications are stored in local storage using Hive. This ensures that users can access their notifications even when offline. New notifications received while offline are saved locally and displayed the next time the app is opened.

* **Local Storage for Chats**: Chats information is stored in local storage using Hive. This ensures that users can access their messages even when offline. New messages received while offline are saved locally and displayed the next time the app is opened.


**Related:** [Flutter#146](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/146) - [Flutter#151](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/151) - [Flutter#154](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/154)

https://github.com/ISIS3510-202410-Team-13/Flutter/assets/78111224/80f069dc-5aca-4f5e-84f0-47fd6575697c

https://github.com/ISIS3510-202410-Team-13/Flutter/assets/69651671/647d0867-fd2b-4680-a1f1-8280d63158f8

https://github.com/ISIS3510-202410-Team-13/Wiki/assets/68788933/c90d915a-1aa9-4490-8ecc-bad79bb1e7c7

# Implemented Local Storage Strategies

> Check out the strategies we implemented in previous sprints [here](https://github.com/ISIS3510-202410-Team-13/Wiki/wiki/S3_Final#implemented-local-storage-strategies)!

In our application, implementing local storage strategies is crucial for enhancing offline functionality and providing a seamless user experience, even in the absence of an internet connection. Here’s a detailed breakdown of our local storage implementation for Sprint 4:

* **Notifications**: Notifications are stored locally using Hive. This allows users to access their notifications offline. When the device regains connectivity, any new notifications are synchronized and displayed.

* **Chat**: Chats are stored locally using Hive. The chat messages, participants information and last typed text are included in the Hive Box. This allows users to read their chats offline. Users can send new messages while offline, which are promptly notified as soon as connectivity comes back and all the new data is updated in the database.

* **Efficiency and Performance**: Accessing data from local storage is significantly faster than fetching it over the internet. This leads to quicker load times and a smoother user experience.

* **Reliability and Data Integrity**: Users can rely on the app to function effectively even when offline. By syncing data whenever an internet connection is available, we ensure that the user's information remains up-to-date.

#### **Advantages of This Approach:**
1. **Enhanced Performance**: Accessing data from local storage is significantly faster than fetching it over the internet, leading to quicker load times and a smoother user experience.
2. **Reliability**: Users can rely on the app to function effectively even when they are offline, which is crucial for mobile applications where constant connectivity cannot be guaranteed.
3. **Data Integrity**: By syncing data whenever the internet connection is available, we ensure that the user's information remains up-to-date across all devices.

**Related:** [Flutter#144](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/144) - [Flutter#154](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/154)

https://github.com/ISIS3510-202410-Team-13/Flutter/assets/78111224/b97ca199-e98b-45f5-b397-804de19dcdf4

https://github.com/ISIS3510-202410-Team-13/Wiki/assets/68788933/9d984c5f-c463-46ca-bcbc-dcc403104160

# Implemented Multithreading Strategies

> Check out the strategies we implemented in previous sprints [here](https://github.com/ISIS3510-202410-Team-13/Wiki/wiki/S3_Final#implemented-multi-threading-strategy)!

In this Sprint, we further enhanced our multi-threading approach by introducing a dedicated "Background Thread" for various services within our application. This thread continuously monitors external events, ensuring immediate interaction within the app without disrupting ongoing user activities. A key implementation includes a background thread that remains vigilant for external notifications, such as the launch of new features. When such events occur, the application is promptly notified, allowing for seamless communication to the user. Likewise, our Chat features use Streams to update themselves based on changes detected in Firestore documents automatically. This strategy ensures that our application can handle these events efficiently without blocking the main thread, thus maintaining a smooth and responsive user experience.

Related: [Flutter#142](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/142) - [Flutter#154](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/154)

https://github.com/ISIS3510-202410-Team-13/Flutter/assets/69651671/c2c3ce6c-da7c-464f-925e-c8df901bb2bc


# Implemented Caching Strategies

> Check out the strategies we implemented in previous sprints [here](https://github.com/ISIS3510-202410-Team-13/Wiki/wiki/S3_Final#implemented-caching-strategies)!

The caching strategy we implemented in Sprint 4 involves storing images and text in notifications and chats to enhance application performance and support eventual connectivity. Here’s a detailed breakdown:

* **Image Caching**: We integrated the `cached_network_image` package to cache images used in notifications and chats. This ensures that images are loaded quickly and are available even when the device is offline.
  
* **Performance Improvement**: Caching images reduces the load on the network and accelerates image rendering, providing a better user experience.

* **Offline Support**: Cached images are available when the device is offline, ensuring that the notifications and chat views remain functional and visually complete.

* **Cache typed text in Chat**: To enhance UX, we cache the text typed by the user on each different chat it has. This way, even if the app closes unexpectedly or the user loses connectivity, it can stay calmed knowing that the app will remember its message the next time it opens the app.

**Related:** [Flutter#149](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/149) - [Flutter#154](https://github.com/ISIS3510-202410-Team-13/Flutter/pull/154)


https://github.com/ISIS3510-202410-Team-13/Wiki/assets/68788933/f84f785b-c971-4a4c-890b-8996eef082fa




# Ethics Video
# Sprint 4 Contributions
## David Santiago Ortiz
## Juan Esteban Cuéllar
## Juan Sebastian Urrea