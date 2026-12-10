All of my tests for my vertical slice have been on a Samsung Galaxy S25, Android 17 on Unity 6000.3.27f2

## Test Case 1
In this test I was testing if the aspect ratio was correct for my device.
It was expected to see the full screen similarly to how it looks on the simulator within Unity.
In reality none of the screen was visible other then assets directly within my canvas.
Due to this fault with in the aspect ratio I made sure all my assets were a child of the canvas along with changing the canvas settings to adapt to the aspect ratio of the screen being used, this was done in commit ac8e295.

## Test Case 2
In this test I was testing to see if a player would lose a heart if they did not serve a customer with in the allotted time of ten seconds.
It was expected that the heart variable should decrease by one and the UI be updated to reflect as such. 
In reality this did happen however for aesthetic reasons I changed the order the hearts went down in from right to rather then left to right in commit 5c1d48a.

## Test Case 3
In this test I was testing to see if the player could only interact with a customer after pouring a drink and only with the tap if they are not currently holding a drink.
I expected to see a player unable to interact with a customer without a drink and a tap with a drink already.
In reality this worked how expected and required no further attention. 
 

