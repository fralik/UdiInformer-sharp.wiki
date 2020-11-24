# UDI Informer

This small utility helps you to catch appointments with UDI, Norway.

For background and motivation, see this [post](https://blog.vadimfrolov.com/automate_udi/).

UDI Informer is designed for two cases you may have after you submit your application:

1. There are no available appointments at the moment. UDI Informer will check periodically for
   available appointments and notify you if there are any. This is known as **Appointment** method
   in UDI Informer.

2. You have an appointment, but you would like to reschedule it to an earlier time. Earlier
   time slots appear from time to time when people give up their appointments. This is known
   as **Reschedule possibility** method in UDI Informer.

## How it works

First, you have to configure the application by providing your UDI login credentials and selecting
the method of operation. Password is stored on your local computer only! And it is stored securely
in Windows Credential Manager. You may find it there under `Generic Credentials -> UdiInformer`.

Once configured, UDI Informer sits in the system tray and runs every 4 hours. Additionally, you may perform
UDI check manually at the moment that suits you by clicking on `Check now`.

You may check the current status by hovering mouse over the app icon in the system tray. You will see
the time of the next check and the results of the latest check.

If UDI check is successful (appointments are available; it is possible to reschedule), then 
a notification is sent and the app icon will turn green.

## Working with applications for citizenship

UDI treats applications for citizenship a bit differently from visa/residence permit applications. Good news that UDI Informer supports citizenship applications. Select `Check citizenship application` in settings in order to work with these applications.

## Credits

Some icons are from Yusuke Kamiyamane's Fugue icon set (Creative Commons Attribution 3.0 license)  
https://p.yusukekamiyamane.com/

