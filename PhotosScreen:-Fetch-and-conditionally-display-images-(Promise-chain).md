## Exercise

#### Setup

1. Clone the `PhotoFavorite` repository from https://github.com/andrekovac/PhotoFavorite if not done yet.
2. Run `git switch 01-a-react-create-list-component` to switch to the `01-a-react-create-list-component` branch, in fact this state: https://github.com/andrekovac/PhotoFavorite/tree/01-a-react-create-list-component

#### Task

Show images in a list and a loading spinner while the images are being fetched.

1. Inside `screen/PhotosScreen` file, fetch the data from [https://picsum.photos/v2/list?page=3&limit=100](https://picsum.photos/v2/list?page=3&limit=100) on its initial render.

   - Take a look at the example inside the [React Native networking docs](https://reactnative.dev/docs/network.html#handling-the-response) which uses `fetch` with a **Promise** chain and a React hook to store the fetched data.
   - Replace the line `.then((json) => setData(json.movies))` with `.then((json) => console.log(json))` to observe the incoming data.
   - You'll see that the desired data lies directly in the returned `json` array (and we don't have a `movies` field). Thus same line must eventually be `.then((json) => setData(json))`.

This stores the json file content inside the local `data` state value.

2. Each entry in the array contains a value `download_url`. Pass this value as a prop to the `Item` component.

3. In the `Item` component, render an `Image` (from the `react-native` package) like so:

   ```tsx
   <Image
     style={{ width: 300, height: 300 }}
     source={{
       uri: download_url,
     }}
   />
   ```

4. Transform the `Image` to a styled component.

5. Show a loading spinner while the data is not yet fetched.

   If you have trouble to implement this subtask, you can find steps for it in the 'hint' section.

6. Discuss within your group:

	- What is suboptimal about the solution with `isLoading`?
	- Which case is not covered well?
  - How could the solution be improved? (No need to implement it)

## Hint

### General Syntax Help

##### useState hook

Unrelated example to remind you of the syntax of a `useState` hook:

```ts
const [shouldPlayFootball, setShouldPlayFootball] = useState(false);
```

##### useEffect hook

Unrelated example to remind you of the syntax of a `useEffect` hook:

```ts
useEffect(() => {
	water(flowers);
}, [flowers]);
```

### Hint for subtask 5

- Conditionally show the `ActivityIndicator` component (from the `react-native` library) when the data is not yet loaded and only show the list of photos when the fetch is done.
- Add a second local state `isLoading`. Set it to `false` as soon as data fetching is over, either successfully or unsuccessfully (resulting in an error). 

## Solution

Solution file `PhotosScreen.tsx`: https://github.com/andrekovac/PhotoFavorite/blob/01-b-fetch-images-promise-chain/src/screens/PhotosScreen.tsx

Solution diff: https://github.com/andrekovac/PhotoFavorite/commit/8910455835382c4e8140089ae1557ffdfa010b6f

Solution branch: https://github.com/andrekovac/PhotoFavorite/tree/01-b-fetch-images-promise-chain