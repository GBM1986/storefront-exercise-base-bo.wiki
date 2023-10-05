## initApp();
get categories send them forward to a function called buildCategories()
It should get 3 products send them forward to a function called buildProductGalleri();
## buildCategories(categoreyArray, elementId);
receive in Array with categorey names with "strings" it has to be connected to a DOM id 
loop through the Array 
Build a Button it should have a "onClick" and that onclick should send the categoreyName forward to a categoreyCallback();
add button elementId to the DOM.
## buildProductGalleri(productArray, elementId, headline);
find the right DOM element by Id
loop through the productArray
Build an innerHTML from the dataObj that we get.
remember to put a onclick on the images tag and it should call productCallback(productId);
## categoreyCallback();
## productCallback(productId);