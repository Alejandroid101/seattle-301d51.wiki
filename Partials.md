A Partial is a piece of HTML code that you can reuse on different pages. It is like a function that can be called upon several times, making it easier to modify and maintain single pieces instead of having to change one by one the parts that need to be modified.
First you crate a directory called partials and in it you write the partials to be reused:

<div class="header clearfix">
        <nav>
            <ul class="nav nav-pills pull-right">
                <li role="presentation"><a href="/">Home</a></li>
            </ul>
            <h3 class="text-muted">Node.js Blog</h3>
        </nav>
    </div>

Then you call it like this whenever you need it and boom!

<%- include('partials/footer') %>

