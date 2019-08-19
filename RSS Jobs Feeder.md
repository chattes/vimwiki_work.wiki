
## Lets Build a RSS News Feeder for JoB Listings from Different Sources

* Stack overflow
*Feed URL*
`
https://stackoverflow.com/jobs/feed?l=India&u=Km&d=20&s=3200000&c=INR&tl=node.js+react-native+reactjs+elixir
`
* Github
* Others ?
### How and what Technology

### IOS

**What will we do**

* Main View with all jobs from a Source(github..)
* Parse XML or JSON Data
* Detail Screen with Job Details shown in WebView

_Here is a neat tutorial on how to parse JSON and XML in Objective-C_
>[Parsing XML and JSON](https://www.appcoda.com/parse-xml-and-json-web-service/)

Once the Data is Parsed we will show it in a TableView

##### Creating the Details View and Navigation

> [Table Detail View and Navigation](https://www.techotopia.com/index.php/Implementing_iOS_8_TableView_Navigation_using_Storyboards_in_Xcode_6_and_Swift#Adding_the_New_Scene_to_the_Storyboard)
>[Navigating Programatically using Segue](https://stackoverflow.com/questions/22759167/how-to-make-a-push-segue-when-a-uitableviewcell-is-selected)

Passing Data in Segue
```objectivec
- (void)prepareForSegue:(UIStoryboardSegue *)segue sender:(id)sender
{
    // Make sure your segue name in storyboard is the same as this line
    if ([[segue identifier] isEqualToString:@"yourSegue"])
    {
        //if you need to pass data to the next controller do it here
    }
}
```

To Be Continued...









* JAVA
* react-native


----------
