// Add item to a list  
onView(withId(R.id.title)).perform(typeText("Text"));  
onView(withId(R.id.btn_add)).perform(click());  

// Check if item exists
onView(withItemText("Ignore")).check(matches(isDisplayed()));

