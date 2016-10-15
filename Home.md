## Models

"Models" are structs where the typical Wordpress field names have been CamelCased, so `post_author` becomes `PostAuthor` and so on.

While you can access attributes directly, this is not suggested, as you should use the Getters and Setters like `GetPostAuthor()` and `SetPostAuthor()`. Using the Setter allows for finer grained updates via `Update()`, otherwise calling `Save()` will update everything.

