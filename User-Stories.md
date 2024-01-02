# Posts

## Creating Posts

  * As a logged in user, I want to be able to post a new image to the Mountr feed.
    
    * When I'm on the `/feed/new` page:

      * I can upload a new image and caption

        * So that I can share my mount collecting adventures with friends

## Viewing Posts

  * As a logged in or logged out user, I want to be able to see recent Mountr posts.

    * When I'm on the `/feed` page:

      * I can view a grid of the 15 most recent images posted

        * So that I can see what mounts other people are collecting or showing off

  * As a logged in or logged out user, I want to be able to view a specific post and its caption and comments

    * When I'm on the `/feed/:id` page:

      * I can view the full contents of the post

        * So that I can see what other people are saying, and leave my own comments on a post

## Updating Posts

  * As a logged in user, I want to be able to edit my Mountr posts by clicking on an edit button on the specific post's page.

    * When I'm on the `/feed/:id` page for a post I own:

      * I can click "Edit" to make permanent changes to my post

        * So that I can fix issues with my post, or update info as needed.

## Deleting Posts

  * As a logged in user, I want to be able to delete my Mountr posts by clicking on a delete button on the specific post's page.

    * When I'm on the `/feed/:id` page for a post I own:

      * I can click "Delete" to permanently delete a specific post

        * So that I can remove any posts I deem no-longer needed or helpful.

# Comments

## Creating Comments

  * As a logged in user, I want to be able to leave a comment on a post.

    * When I'm on the `/feed/:id` page for a post I want to comment on:

      * I can click on the "Leave A Comment" button
  
        * So that I can leave a comment or reply on any post

## Viewing Comments

  * As a logged in or logged out user, I want to be able to see the comments left on any post.

    * When I'm on the `/feed/:id` page for a post I want to view the comments for:

      * I can see the ten most recent comments on the post

        * So that I can see what others are saying, and leave my own input.

## Updating Comments

  * As a logged in user, I want to be able to edit my comments by clicking an Edit button associated with the comment.

    * When on the `/feed/:id` page for a post I want to edit my comment on:

      * I can click "Edit" next to a comment I own to make permanent changes to it.

        * So that I can fix any errors or update info in my comments.

## Deleting Comments

  * As a logged in user, I want to be able to delete my comments by clicking a Delete button associated with the comment.

    * When on the `/feed/:id` page for a post I want to delete a comment on:

      * I can click "Delete" to permanently delete a specific comment

        * So that I can remove any comments I deem no-longer needed or helpful.