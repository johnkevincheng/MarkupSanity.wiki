If your project supports custom tags and attributes, for example the below

    <myContainer myId="101">
        <div>
            <a href=\"www.google.com\">Click Me</a>
        </div>
    </myContainer>

the tag and attribute `myContainer` and `myId` needs to be added to the appropriate custom whitelists. Using the default whitelists shall result in an empty string, because while `div` and `a` are whitelisted, the parent `myContainer` tag is not, and thus everything within it are also removed.

For the above example to be accepted, the following custom whitelists must be used.

    var myTags = new List<String>() { "myContainer", "div", "a" };
    var myAttributes = new List<String>() { "myId", "href" };