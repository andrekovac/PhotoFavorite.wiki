## Exercise

#### Setup

1. Clone the `PhotoFavorite` repository from https://github.com/andrekovac/PhotoFavorite if not done yet.
2. Run `git switch basic-configuration` to switch to the `basic-configuration` branch, in fact this state: https://github.com/andrekovac/PhotoFavorite/tree/basic-configuration

#### Task

Create a list component called `PhotoList` which will eventually be the list of photos, but for now it only contains a list of **100** `View` elements as place holder (for example **blue** squared boxes with height and width of `300px`).

So this list also does not yet contain any fetched data.

#### Steps

1. Type "React Native List" into google to find the commonly used list component. What's its name? (Check out the `Bonus` section in case you're unsure you found the right component)

    - Check out the documentation of that component.
    
    - **Hint**: This is how the documentation page of the component looks like:
    
<p align="center">
    <img alt="Welcome Screen iOS" src="https://github.com/andrekovac/PhotoFavorite/blob/main/docs/images/flatlist-documentation.png?raw=true" width="700" />
</p>

2. The documentation contains an Expo Snack example called `flatlist-simple`. Create a `PhotoList` component and copy all of the code of the example into it to display the list just as it is in the example:
	 
   - Use the same `DATA` array as in the example in the React Native Documentation for now.
   - Remove the `SafeAreaView` - we don't need it in the `PhotoList` **component**. It should only be used in **screens**.
   - The styles use the React Native `StyleSheet`. Import `StyleSheet` from `react-native` at the top of the file. In part 4 of this exercise you'll change the styles to `styled-components`. Don't do it yet.

3. Render the `PhotoList` component inside the `PhotosScreen` screen.

4. Change the `StyleSheet` styles to styled components. This is a good exercise to examine the differences of both styling approaches.

5. Could you see the result just as displayed in the preview? Yes? -> Now replace the `DATA` array with the following array `placeholderList`:

  ```tsx
  type ItemT = {
  	id: string;
  	title: string;
	};

  const placeholderList: ItemT[] = Array(100)
    .fill(0)
    .map((_, i) => ({ id: String(i + 1), title: `Title ${i + 1}` }));
  ```
  
   - This way you have 100 elements in the list which are of type `ItemT`.
   - P.S. Here the [map function](https://www.w3schools.com/jsref/jsref_map.asp) is used which is commonly used when applying functional programming patterns.

6. Formatting:

  - Make each list item quadratic by setting its width and height.
  - Display the `title` of each item in the center of the box (see the screenshot below on how it should look like eventually)

## Hint

#### Which component to use?

The right component to use is [FlatList](https://reactnative.dev/docs/flatlist.html). 
It implements lazy-loading and is efficient for long lists. `ScrollView` has to load all items first before rendering.

## Solution

PhotoScreen solution: https://github.com/andrekovac/PhotoFavorite/blob/01-a-react-create-list-component/src/screens/PhotosScreen.tsx

Check out branch `01-a-react-create-list-component`: https://github.com/andrekovac/PhotoFavorite/tree/01-a-react-create-list-component