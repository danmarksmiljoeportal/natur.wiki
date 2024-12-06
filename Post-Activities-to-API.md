Please refer to Swagger for reference when we refer to methods in the API. List of Swagger endpoints is [here](https://github.com/danmarksmiljoeportal/natur/wiki).

You will use the method `POST/activities` to create a new activity. But before you can do this, you need to investigate how to format your input object. This requires extensive configuration of your data.

# Activity Type
Before you post an Activity, you need to find out what type of Activity Type it will belong to.
You can find the list of Activity Types via the method `GET/metadata/programs`.
What you need is the `id` of active children programs. Fx.
![image](https://github.com/user-attachments/assets/b8f6e883-d1ae-4c47-9d93-2fc0efb3ba78)

# Activity Type Definition
Once you have found the `id` of the relevant activity type, you need to know how that activity type is configured.