Here is an example of how to create a Post via the direct method:

```go
a, err := NewMysqlAdapterEx(`../gopress.db.yml`)
if err != nil {
	// handle error
	return
}
file, err := os.OpenFile("adapter.log", os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0666)
if err != nil {
	//handle error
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
...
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
A DBValue is an interface, one is provided with the Adapter:

```go
type DBValue interface {
	AsInt() (int, error)
	AsInt32() (int32, error)
	AsInt64() (int64, error)
	AsFloat32() (float32, error)
	AsFloat64() (float64, error)
	AsString() (string, error)
	AsDateTime() (*DateTime, error)
	SetInternalValue(string, string)
}

type MysqlValue struct {
	_v       string
	_k       string
	_adapter Adapter
}

func (v *MysqlValue) SetInternalValue(key, value string) {
	v._v = value
	v._k = key

}
func (v *MysqlValue) AsString() (string, error) {
	return v._v, nil
}
func (v *MysqlValue) AsInt() (int, error) {
	i, err := strconv.ParseInt(v._v, 10, 32)
	return int(i), err
}
func (v *MysqlValue) AsInt32() (int32, error) {
	i, err := strconv.ParseInt(v._v, 10, 32)
	return int32(i), err
}
func (v *MysqlValue) AsInt64() (int64, error) {
	i, err := strconv.ParseInt(v._v, 10, 64)
	return i, err
}
func (v *MysqlValue) AsFloat32() (float32, error) {
	i, err := strconv.ParseFloat(v._v, 32)
	if err != nil {
		return 0.0, err
	}
	return float32(i), err
}
func (v *MysqlValue) AsFloat64() (float64, error) {
	i, err := strconv.ParseFloat(v._v, 64)
	if err != nil {
		return 0.0, err
	}
	return i, err
}

func (v *MysqlValue) AsDateTime() (*DateTime, error) {
	dt := NewDateTime(v._adapter)
	err := dt.FromString(v._v)
	if err != nil {
		return &DateTime{}, err
	}
	return dt, nil
}

func NewMysqlValue(a Adapter) *MysqlValue {
	return &MysqlValue{_adapter: a}
}
```