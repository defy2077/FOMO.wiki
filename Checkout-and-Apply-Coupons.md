As a user, when I click on Book Cab/Vehicle, I am can view the Checkout screen with the details and options:

![](https://github.com/defy2077/FOMO/blob/main/Checkout1.png?raw=true)
 
Checkout Screen:

![](https://github.com/defy2077/FOMO/blob/main/Checkout2.png?raw=true)
 
Booking Details: 
On the top of the Checkout screen, we have the Booking details. it consists of the following:
Start Destination: Captured based on the Entry by the User in the Booking Screen.
End Destination: Captured based on the Entry by the User in the Booking Screen.
Map: There consists of a Map as seen above with a Start Pin & End Pin based on the Capture on the Booking Screen

Add Coupon Section:

![](https://github.com/defy2077/FOMO/blob/main/Checkout3.png?raw=true)
 
As seen in the above wireframe, when a user clicks on the Coupons sections, the user will be directed to another screen called the Apply Coupons screen where the user will be able to select a set of available coupons. 
A set of conditions will be present for the coupons depending on the type of coupon. It could be based on the type of card used, Ride cost , discount coupons, etc. 
e “
Therefore each coupon needs to be Configured and there should be Conditions for each of them.
If the conditions are met, users will be directed to the Payment screen
There are mainly 3 types of Coupons:
1) User Discount which will be applicable for all users without any conditions.
2) Coupons which are based on certain conditions like Ride cost or Special Discounts for a set of users etc...
3) Payments are based on the Type of Payment used and therefore have dependencies on the Payment Screen.
•	If it is based on the Type of Payment, Users will be able to only use the Type of Payment under which the coupon is applicable.
Validation Messages:
A validation Message should be present for Each coupon telling users the condition under which a 
If there are no Coupons for a User, the Coupons screen should show a Message: “No Coupons Available”
Billing Details:
Ride Cost:
•	Ride of a ride is based on a Cost Calculator built at the backend. 
Discount/Coupons Added :
•	If a Coupon is Added, Depending on the Coupon, Discount is Added, Else the Value is 0 and it will not be present on the Billing details 
Total Cost :
•	Estimated Total Cost of the Ride. 
This is the aggregate of { Ride cost - Discount/Coupons( If Applicable) }
