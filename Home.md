# Code Free Version

1. Go to [RAWGraphs](http://rawgraphs.io/)
2. Click the `Use It Now` button
3. Click from URL
4. Copy https://fortlauderdale.data.socrata.com/api/views/7cht-qcbm/rows.csv?accessType=DOWNLOAD into the textbox
5. Scroll down
6. click `Circle Packing`
7. Drag and Drop `Offense` into `Hierarchy` and `Color`

# Add some Code

## Step 0

1. Clone this repository
2. Copy Step_0 into your working directory
3. Open Index.html
4. You should see `Welcome to Code for Fort Lauderdale!`
5. Open the dev console
6. Set `app.message` to another value
7. You should see the new value
8. Open the `index.js` file and see how we are wiring up Vue
9. We need to create anything here that we would like to be reactive to changes within our application

## Step 1

1. Add the following code block to the `index.html` file under the div
```
    <ul>
        <li v-on:click="showLongestToReport">Get the violent crime incidents in Fort Lauderdale (Click to find out)
            <ol>
                {{message}}
            </ol>
        </li>
    </ul>
```
2. Add the following script reference above the reference to `index.js` in `index.html`
    <script src="https://unpkg.com/vue-resource@1.3.4/dist/vue-resource.min.js"></script>
3. We're going to leverage the vue http client
4. Open `index.js`
5. Add the following code block under data when we instantiate Vue
```
    methods: {
        showLongestToReport: function(){
            this.$http.get('https://fortlauderdale.data.socrata.com/resource/7cht-qcbm.json').then(response => {
              this.$data.message = response.body;
            }, response => {
              console.log(response);
            });
        }
    },
```
## Step 2

1. Open `index.html`
2. Wrap `{{ message }}` in `<li>` and `</li>` tags
3. Change the text `Get the violent crime incidents in Fort Lauderdale (Click to find out)` to `Top 5 shortest to Report (Click to find out)`
4. Replace the `get` function success handler with the following block of code
            var items = response.body;
        items.sort(function(x, y){
          function timeToReport(x){
            return new Date(Date.parse(x.date_rept)) - new Date(Date.parse(x.date_occu));
          };
          return timeToReport(x) - timeToReport(y);
        });
        this.$data.message = items.slice(0,5);
5. This will sort the items by time to report and take the 5 shortest incidents

## Step 3

1. Open `index.html`
2. Replace the `<li>...</li>` markup with the following block
               <li v-for="item in test">
             Incident #{{ item.incidentid }} offense {{ item.offense }} occured at {{ item.date_occu }} and was reported at {{ item.date_rept }}
           </li>
3. This makes it slightly more readable