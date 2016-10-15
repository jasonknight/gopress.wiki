Here is an example of how to create a Post:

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