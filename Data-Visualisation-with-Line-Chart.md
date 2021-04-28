## More about the Line chart

- Our main app has two main Components: SideBar and Map. And Line chart is part of SideBar
- [react-charts](https://www.npmjs.com/package/react-charts) npm package was used to make the line chart. 
- The input values were stored in the URL and session storage was also used. 

## Plotting graph of multiple countries on the same graph:
* For this a state variable was used to store the list of countries selected by the user
* Now every time a new country was added its data was fetched and then passed to the `Chart` Component of react-charts so that re-rendering is done

Source code of [line chart component](https://github.com/piyushnanwani/greenhouse-doodle/blob/main/src/components/sidebar/graph.js)