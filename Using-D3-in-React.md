There are several libraries that can be used to make graphs in javascript. For this course we used the library D3.js. **D3.js** is described on the website as:

> A library for manipulating documents based on data. ([Source](https://d3js.org/))

During the course [frontend data](https://github.com/veerleprins/frontend-data/) we already worked with D3 with vanilla javascript. Now the intention was to use this in combination with the chosen framework. So in my case **React**.

## Install D3 within react

To load D3 via React I started by searching online for the best way to do this. I already knew that I didn't want to load D3 as a script tag and started looking for another solution. So I ended up on a site where D3 is downloaded via npm ([Source](https://www.freecodecamp.org/news/how-to-get-started-with-d3-and-react-c7da74a5bd9f/)). I installed D3 by typing the following into my console:

```
$ npm install d3 --save
```

Then I was able to import certain methods of D3 within my components at the top by typing:

```javascript
import { ... } from 'd3';
```

Note: In place of the three dots there is usually the name of a specific method you want to import.

Luckily the download of d3 went without errors so I could start making the graphs.

## Creating a bar chart

My first goal was to make a bar chart. But with this, I really wanted to challenge myself by doing this using components. But, first I started by creating a bar chart literally only within my _App_ component. I only made the rectangles for the bars (so without the axes). I did this with the help of [Curran Kelleher's](https://www.youtube.com/watch?v=ZpBPLpgIvu8&ab_channel=CurranKelleher) React with D3 tutorial.

At the top of my App component I called up the parts I needed to create the bar chart. I did this by importing the **scaleBand**, **scaleLinear** and **max** from d3:

```javascript
import { scaleBand, scaleLinear, max } from "d3";
```

Then I copied and pasted the **xScale** and **yScale** variables that I had already created during the _frontend-data_ course. Of course I changed the keys since my dataset was different now:

```javascript
const yScale = scaleBand()
  .domain(electric.map((d) => d.brand))
  .range([0, height]);

const xScale = scaleLinear()
  .domain([0, max(electric, (d) => d.value)])
  .range([0, width]);
```

This went well, but then came the hardest part. Instead of creating a group element and using method chaining, I now planned to create the elements within jsx right away. By mapping over the data, I could then create a _rectangle_ per element that I placed in a svg.

```javascript
<svg width={width} height={height}>
  {electric.map((d) => (
    <rect
      x={0}
      y={yScale(d.brand)}
      width={xScale(d.value)}
      height={yScale.bandwidth()}
    />
  ))}
</svg>
```

That's how I made my first bar chart! But I did have a warning in my console:

```
Warning: Each child in a list should have a unique "key" prop.
```

At the beginning I ignored this because the bar chart worked. But what I did wrong is that React asks for a key within the children of a map or foreach to keep track of which item the loop is on. I eventually solved this by simply passing a _key attribute_ to the rect tag with a specific value in it. I solved this as I had to fix all warnings to be able to deploy my site. You can read more about this on the page: [Wiki - Deploying the Application](https://github.com/veerleprins/frontend-applications/wiki/Deploying-the-Application)

After this I decided to add the axes to the graph. Despite the help of _Curran Kelleher's_ tutorials, this didn't quite work out the way I wanted. In Curran's tutorial he makes a bar chart from left to right while I wanted a bar chart from bottom to top. When I tried to adjust this, I got no errors but didn't see my rectangles appear on the screen. In hindsight, this had to do with the scaleBand and scaleLinear that I forgot to swap.

When I flipped the scaleBand and scaleLinear my bar chart finally worked the way I wanted. But my code was still inside the app component at this point:

```javascript
<svg width={width} height={height}>
  <g transform={`translate(${margin.left}, ${margin.top})`}>
    {xScale.ticks().map((tickValue) => (
      <g key={tickValue} transform={`translate(${xScale(tickValue)}, 0)`}>
        <line y2={innerHeight} stroke="black" />
        <text y={innerHeight + 3} dy=".71em" style={{ textAnchor: "middle" }}>
          {tickValue}
        </text>
      </g>
    ))}
    {yScale.domain().map((tickValue) => (
      <text
        key={tickValue}
        style={{ textAnchor: "end" }}
        x={-3}
        dy=".32em"
        y={yScale(tickValue) + yScale.bandwidth() / 2}
      >
        {tickValue}
      </text>
    ))}
    {electric.map((d) => (
      <rect
        key={d.brand}
        x={0}
        y={yScale(d.brand)}
        width={xScale(d.value)}
        height={yScale.bandwidth()}
      />
    ))}
  </g>
</svg>
```

For this reason I started splitting the code into different components. First I created three files / components for this: The _axisBottom.js_, _axisLeft.js_ and the _bars.js_. Below you can see my code per component:

```javascript
// Axis bottom component:
export const AxisBottom = ({ xScale, innerHeight }) =>
  xScale.domain().map((tickValue) => (
    <text
      key={tickValue}
      y={xScale(tickValue) + xScale.bandwidth() / 2}
      x={-innerHeight - 10}
      style={{ textAnchor: "end" }}
      transform={`rotate(-90)`}
    >
      {tickValue}
    </text>
  ));
```

```javascript
// Axis left component:
export const AxisLeft = ({ yScale, innerWidth, tickFormat }) =>
  yScale.ticks().map((tickValue) => (
    <g key={tickValue} transform={`translate(0, ${yScale(tickValue)})`}>
      <line className="lines" x2={innerWidth} />
      <text x={-3} dy=".32em" style={{ textAnchor: "end" }}>
        {tickFormat(tickValue)}
      </text>
    </g>
  ));
```

```javascript
// Bars component:
export const Bars = ({ data, yScale, xScale, xValue, yValue, innerHeight }) => {
  return (
    <>
      {data.map((d) => (
        <rect
          key={xValue(d)}
          className="bars"
          cursor="pointer"
          x={xScale(xValue(d))}
          y={yScale(yValue(d))}
          height={innerHeight - yScale(yValue(d))}
          width={xScale.bandwidth()}
          onClick={() => {
            console.log(xValue(d), yValue(d));
          }}
        />
      ))}
    </>
  );
};
```

I put these components in my folder 'atoms' and in my App component I called these three components and gave the props:

```javascript
import { AxisBottom } from './Components/Atoms/AxisBottom';
import { AxisLeft } from './Components/Atoms/AxisLeft';
import { Bars } from './Components/Atoms/Bars';

function App () {
  const xValue = d => d.value;
  const yValue = d => d.brand;

  const yScale = scaleBand()
    .domain(electric.map(yValue))
    .range([0, innerHeight]);

  const xScale = scaleLinear()
    .domain([0, max(electric, xValue)])
    .range([0, innerWidth]);

  return <div className="App">
    <svg width={width} height={height}>
      <g transform={`translate(${margin.left}, ${margin.top})`}>
        <AxisBottom xScale={xScale} innerHeight={innerHeight}/>
        <AxisLeft yScale={yScale} />
        <Bars
          data={electric}
          xScale={xScale}
          yScale={yScale}
          xValue={xValue}
          yValue={yValue}
        />
        </g>
    </svg>
}
```

Then my first visualization was ready.

To be continued...
