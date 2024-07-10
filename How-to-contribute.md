👋 Hi! 

If you read this, it is probably because you want to help me grow [Dataviz-inspiration.com](https://www.dataviz-inspiration.com).

Thank you _so much_ for this!


# A tour of the project

Dataviz inspiration is a list of all the dataviz projects I love. 
A bit like a Pinterest wall of graphs.


# viz-list.ts

The file `viz-list.ts` is the only one you will have to edit. It is a big javascript object that lists all the "projects".
Each item in the array looks like this:

```
{
    id: 2,
    title: "Covid 19 Dashboard - India",
    date: new Date(2021, 10),
    author: "Group of dedicated volunteers",
    url: "https://www.covid19india.org",
    img: [
        { full: "covid19India.png", zoom: "covid19India-zoom.png", chartId: ["map", "bubbleMap"] },
        { full: "covid19India-bar.png", zoom: "covid19India-bar-zoom.png", chartId: ["barplot"] },
        { full: "covid19India-line.png", zoom: "covid19India-line-zoom.png", chartId: ["line"] }
    ],
    contextDescription: "The covid crisis is a world wide pandemic and India is certainly not spared. Some volunteer decided to create a dashboard to help Indian politics to take information driven decisions.",
    chartDescription: "A dashboard describing the spread of Covid 19 in India. Highly interactive with a pretty slick design. Dark mode support, many different types of viz with smooth transition between dataset.",
    tools: [{ name: "react", link: "https://github.com/covid19india/covid19india-react" }, { name: "d3.js", link: "https://github.com/covid19india/covid19india-react" }],
    luminosity: ["light", "dark"],
    interactive: true
},
```

Explanation of each property:
