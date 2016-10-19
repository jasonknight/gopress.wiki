The Adapter is your window into the data source. I can't help but make abstractions, so instead of using sql directly, I wrapped it in an interface that you can re-implement in your own code if you don't like mine, or need some special features, like accessing a split database etc. It also allows you to seamlessly move or interact with multiple databases simultaneously.

```go
type LogFilter func(string, string) string
type Adapter interface {
	Open(string, string, string, string) error
	Close()
	Query(string) ([]map[string]DBValue, error)
	Execute(string) error
	LastInsertedId() int64
	AffectedRows() int64
	DatabasePrefix() string
	LogInfo(string)
	LogError(error)
	LogDebug(string)
	SetLogs(io.Writer)
	SetLogFilter(LogFilter)
	Oops(string) error
	NewDBValue() DBValue
}
```

One thing the Adapter allows is logging, you basically provide and io.writer and plug your own logging backend, or log file etc. The most interesting thing is the DBValue Map:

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
```

It is used like this in the `Query(string)` function:

```go
columns, err := rows.Columns()
if err != nil {
	return nil, err
}
values := make([]sql.RawBytes, len(columns))
scanArgs := make([]interface{}, len(values))
for i := range values {
	scanArgs[i] = &values[i]
}
for rows.Next() {
	err = rows.Scan(scanArgs...)
	if err != nil {
		return nil, err
	}
	res := make(map[string]DBValue)
	for i, col := range values {
		k := columns[i]
		res[k] = a.NewDBValue()
		res[k].SetInternalValue(k, string(col))
	}
	*results = append(*results, res)
}
```

## LogFilter

Logging the SQL inside your app is pretty essential to diagnosing a problem, so the logging system is abstracted onto `io.Writer` which you can provide. You can set each log type to a different `io.writer` and further you can supply a log filter if you need to reduce log spam trying to track something down.

```go
a.SetLogFilter(func (tag string,val string) string {
    if tag == `INFO` || tag == `DEBUG` {
        return ``
    }
    return val
})  
```

If you want to filter out everything, you can also `a.SetInfoLog(ioutil.Discard)` etc. The filter is really there only if you want to do something fancy, like match with a regex etc.