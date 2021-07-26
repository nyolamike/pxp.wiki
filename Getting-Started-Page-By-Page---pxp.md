# Why ?
  _"Sometimes you just want to use jquery"_

  no cli, no virtual dom, no state management, no that then this bla bla bla ... <br/>
  but yet you need to break your monolith into components and pages, thats all.


  I mean, its natural to build things page by page, <br/> 
  but reuse several items/components accross several pages. <br/>
  pxp is a very simple library that just does that, nothing fancy really.

# Preface

  In this wiki we are going to create a small application to illustrate <br>
  several aspects of pxp.
  * Installation
  * Routing
  * Creating Pages
  * Navigating Between Pages
  * Creating Dom Elements
  * Creating Reusable Components
  * Attaching Events To Dom Elements
  * Capturing Form Inputs
  * Validating Form Inputs
  * Posting Data To A Backend Server -API
  * Redirecting routes
  * Authentication Before Entering A Route/Path
  * Setting Up Resuable Layouts/ Master Pages
  * Fetching Data From A Backend Server -API
  * Utility Functions



# What we shall need for the example

  To create something that looks nice, we are going to make use of <br/>
  already written open source code.
  
  * Bootstrap SB Admin template _(but not all of it)_, get it from [Their Cool Website](https://startbootstrap.com/theme/sb-admin-2)
  * pxp library, get it from [The CDN](https://cdn.pxp.js.com)


# Alternative - video tutorials

  For those who love motion pictures of code, please visit this youtube channel <br/>
  [Creating SPA in Jquery - a pxp introduction](https://youtube.com/567775)


# Games Plan - What we shall be building
  
  An expenses tracker --
  [expx](https://expx.com)

  An app that keeps record of your expenditure, it will has the following things
  1. A login page
  2. A forgot password page
  3. A password reset page
  4. A signup page
  5. A Master/ Main Layout - Navigation
  5. A dashboard page
  6. A transactions Page
     * A Table Of Transactions with custom pagination and sorting
     * A Create Transaction Model
     * An Edit Transaction Model
     * A Delete Trasaction Model
  10. A Categories Page
  11. A Sub Categories Page
  12. Edit Profile Page

  <br/>
  The animated giff below is a simple illustration


  