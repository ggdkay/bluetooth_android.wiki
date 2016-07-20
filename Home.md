#Something about android bluetooth 
> * createBond
> * removeBond
> * connectA2DP (**Advance Audio Distribution Profile**)
> * connectHFP (**Hand Free Profile**)
> * startDiscovery
> * cancleDiscovery

###createBond()
selectDevice.createBond();


###removeBond()
> way1:

[AVRCP,HSP,HFP,A2DP](http://willings.me/article/android-bluetooth-profile-uuid/)
```java
 try {
      Method m = selectDevice.getClass().
      getMethod("removeBond", (Class[]) null);
       
          m.invoke(selectDevice, (Object[]) null);
          
     } catch (Exception e){
          Log.e("tan", e.getMessage());
    }

```
     
from:
[BluetoothDevice](http://stackoverflow.com/questions/23076641/ble-device-bonding-remove-automatically-in-android)


> way2:

```java
 Class btClass = selectDevice.getClass();
         try {    
         ClsUtils.removeBond(btClass,selectDevice);
              }catch (Exception e){
                  e.printStackTrace();
              }
```




