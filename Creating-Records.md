Here is an example of how to create a Post via the direct method:

```go
a, err := NewMysqlAdapterEx(`../gopress.db.yml`)
if err != nil {
	t.Errorf(`could not load ../gopress.db.yml %s`, err)
	return
}
file, err := os.OpenFile("adapter.log", os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0666)
if err != nil {
	t.Errorf("Failed to open log file %s", err)
}
a.SetLogs(file)
model := NewPost(a)
model.PostAuthor = int64(randomInteger())
model.PostDate = randomDateTime(a)
model.PostDateGmt = randomDateTime(a)
model.PostContent = randomString(25)
model.PostTitle = randomString(25)
model.PostExcerpt = randomString(25)
model.PostStatus = randomString(19)
model.CommentStatus = randomString(19)
model.PingStatus = randomString(19)
model.PostPassword = randomString(19)
model.PostName = randomString(19)
model.ToPing = randomString(25)
model.Pinged = randomString(25)
model.PostModified = randomDateTime(a)
model.PostModifiedGmt = randomDateTime(a)
model.PostContentFiltered = randomString(25)
model.PostParent = int64(randomInteger())
model.Guid = randomString(19)
model.MenuOrder = randomInteger()
model.PostType = randomString(19)
model.PostMimeType = randomString(19)
model.CommentCount = int64(randomInteger())

_, err = model.Create()
```

Creating it from a map of DBValues:

```go
a := NewMysqlAdapter("wp_")
o := NewPost(a)
m := make(map[string]DBValue)
m["ID"] = a.NewDBValue()
m["ID"].SetInternalValue("ID", strconv.Itoa(999))
m["post_author"] = a.NewDBValue()
m["post_author"].SetInternalValue("post_author", strconv.Itoa(999))
...
m["post_content"] = a.NewDBValue()
m["post_content"].SetInternalValue("post_content", "AString")
m["post_title"] = a.NewDBValue()
m["post_title"].SetInternalValue("post_title", "AString")
m["post_excerpt"] = a.NewDBValue()
m["post_excerpt"].SetInternalValue("post_excerpt", "AString")
m["post_status"] = a.NewDBValue()
m["post_status"].SetInternalValue("post_status", "AString")
m["comment_status"] = a.NewDBValue()
m["comment_status"].SetInternalValue("comment_status", "AString")
...
m["to_ping"] = a.NewDBValue()
m["to_ping"].SetInternalValue("to_ping", "AString")
m["pinged"] = a.NewDBValue()
m["pinged"].SetInternalValue("pinged", "AString")
m["post_modified"] = a.NewDBValue()
m["post_modified"].SetInternalValue("post_modified", "2016-01-01 10:50:23")
...
m["post_mime_type"] = a.NewDBValue()
m["post_mime_type"].SetInternalValue("post_mime_type", "AString")
m["comment_count"] = a.NewDBValue()
m["comment_count"].SetInternalValue("comment_count", strconv.Itoa(999))

err := o.FromDBValueMap(m)
if err != nil {
//handle
}
_, err = o.Create()
```

