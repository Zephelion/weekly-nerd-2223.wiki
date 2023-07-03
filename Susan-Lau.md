# Weekly Nerd 17th of February

## Overview
This weeks weekly nerd was about enhancing static HTML with dynamic HTML given By Susan Lau.

### Campspace
Campspace is a website that facilitates unique camping experiences by connecting landowners with individuals looking for alternative camping options. The platform allows people to rent private land for camping, offering a variety of outdoor spaces such as gardens, meadows, farms, and private properties for travelers to set up their tents or park their campers.

### Dynamic HTML vs Static HTML
Susan Lau talked about the benefits of using Dynamic HTML instead of static.
Dynamic HTML templating provides numerous advantages over static HTML. It offers flexibility by allowing the generation of HTML content dynamically, based on factors like user input or real-time data, creating personalized and interactive web experiences. Reusability is enhanced as dynamic templates can be applied to multiple pages or sections, reducing redundancy and simplifying maintenance. A website like Campspace uses the PHP framework called symfony in order to handle that.

```html
<body>
    <h1>{{ product.name }}</h1>
    <p>{{ product.description }}</p>
    <p>Price: ${{ product.price }}</p>
</body>
```

Above is a example code how a webapplication would get data from a database and dynamically render them based on some conditions.