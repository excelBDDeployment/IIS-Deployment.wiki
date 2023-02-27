
You have completed all the required things needed deploy a Application on IIS Server. There are couple more steps that you need to follow.

# Remove `HTTP` Binding 

* Open `IIS Manager` Select your `SITE` then click `Bindings`. Now Select your domain where `Type` is `http` & `Port` is `80` then Remove this site -> Click `Close`

![image](https://user-images.githubusercontent.com/106147860/221405945-2e862aa7-efe0-48ce-a3af-6c2f0f72224c.png)

* After removing the `http` binding, `Restart` your Site

![image](https://user-images.githubusercontent.com/106147860/221405977-e5d47bff-1907-4646-92e8-aef74d4901fa.png)

* Now Apply this thing on `Web` & `Api` Site too.

* Once you have done everything, then click on `Browse Website` 

**Congratulations You Have Successfully Deployed Your Application On IIS Server!**

# Browse Web Apps `https://staging-sc.arcapps.org`

![image](https://user-images.githubusercontent.com/106147860/221406041-ad4a85fe-7cf8-468b-bbad-a3eed19eaea9.png)
