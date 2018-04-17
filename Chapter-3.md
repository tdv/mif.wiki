# Web service. Parameters processing

This chapter is a continuation of the previous chapter. This chapter will be considered mechanisms for parsing URL parameters and http-headers processing. Take a look at the following code
```cpp
class EchoService
    : public Mif::Net::Http::WebService
{
public:
    EchoService(std::string const &locationPrefix)
    {
        AddHandler(locationPrefix + "/text", this, &EchoService::EchoText);
        AddHandler(locationPrefix + "/headers", this, &EchoService::EchoHeaders);
        AddHandler(locationPrefix + "/params", this, &EchoService::EchoParams);
        AddHandler(locationPrefix + "/prm", this, &EchoService::EchoPrm);
        AddHandler(locationPrefix + "/stat", this, &EchoService::Stat);
    }

private:
    std::string EchoText(Content<std::string> const &content)
    {
        return "Echo from server: \"" + content.Get() + "\"\n";
    }

    std::string EchoHeaders(Headers const &headers)
    {
        return "Echo from server:\n" + ToString(headers.Get()) + "\n";
    }

    std::string EchoParams(Params const &params)
    {
        return "Echo from server:\n" + ToString(params.Get()) + "\n";
    }

    std::string EchoPrm(Prm<std::string, Name("prm1")> const &prm1,
                        Prm<int, Name("prm2")> const &prm2,
                        Prm<std::set<std::string>, Name("prm3")> const &prm3)
    {
        if (!prm1)
            throw std::invalid_argument{"No prm1."};
        if (!prm2)
            throw std::invalid_argument{"No prm2."};
        if (!prm3)
            throw std::invalid_argument{"No prm3."};
        return "Echo from server:\n"
                "\tPrm1: " + prm1.Get() + "\n"
                "\tPrm2: " + std::to_string(prm2.Get()) + "\n"
                "\tPrm3: (" + boost::algorithm::join(prm3.Get(), ",") + ")\n";
    }

    std::string Stat()
    {
        std::set<std::string> items;
        auto const &stat = GetStatistics();
        std::transform(std::begin(stat.resources), std::end(stat.resources),
                std::inserter(items, std::begin(items)),
                [] (typename std::decay<decltype(stat.resources)>::type::value_type const &i)
                {
                    std::string item = "Resource: " + i.first + "\n";
                    item += "\tTotal: " + std::to_string(i.second.total) + "\n";
                    item += "\tBad: " + std::to_string(i.second.bad) + "\n";
                    return item;
                }
            );
        return boost::algorithm::join(items, "\n");
    }

    std::string ToString(std::map<std::string, std::string> const &map) const
    {
        std::set<std::string> items;
        std::transform(std::begin(map), std::end(map),
                std::inserter(items, std::begin(items)),
                [] (typename std::decay<decltype(map)>::type::value_type const &i)
                {
                    return i.first + ": " + i.second;
                }
            );
        return boost::algorithm::join(items, "\n");
    }
};
```
This is a handler designed to demonstrate the capabilities of URL parameters processing and http-headers. This is not all of the web service code. The web service is similar to the code from the previous chapter and is not interesting here. The handler can return of:
- plain text from the request body
- all headers in json format
- all URL query parameters in json format
- some parameters that were parsed  and cast to particular types
- statistics of the number of request made

Parameters of all handlers are not arbitrary. Each of the parameters can be one of the following types:
- Content
- Headers
- Params
- Prm
- ParamPack
These are the classes defined in the WebService class. The next part of the chapter will be to consider each of classes

## Content
This class is intended to extract data from the body of the http request. The chapter considers a very simple example demonstrating the extraction of data from the body of the http request as raw string. But this class can be used in more complex solutions. For example, to extract data from the body and automatically convert to one of the user-defined reflectable structures. Working with reflectable user-defined data structures will be considered in the next chapter. To extract the reflectable user-defined data structures, you can use any deserializer from any data formats. MIF allows you to use Json, Xml data serialization. But you can make your serialization in the needed for you data format.

## Headers
The Headers class is a simple class similar to boost::optional, which provides access to HTTP request headers like as map of strings. It can be used to simply search for one of the request headers you need.

## Params
Params is a simple class, similar to the Headers class and intended to simple access the parameters of a URL request. All parameters provided by the Params class can be obtained as strings without casting to the desired type.

## Prm
This class allows you to do a lot of interesting things. And this class already allows to extract  by name parameters from URLs with automatic casting to the desired type. This class works like boost::optional and can be used to process optional parameters. When you declare a parameter of type Prm, you must specify a particular type for casting and name of parameter. You can use the following types:
- std::string
- all integral types
- a float pointing types
- containers such as std::list, std::vector, std::set (without complex value types for containers similar to std::map). As a delimiter for the values ​​of the container elements in the URL, you must use semicolon.
- date and time types from boost::posix_time. In addition you can create your own URL parameter parser.
```cpp
using Date = boost::posix_time::ptime::date_type;
using Time = boost::posix_time::ptime::time_duration_type;
using Timestamp = boost::posix_time::ptime;

// ....

void AnyHandler(Prm<Date, Name("d")> const &date,
        Prm<Time, Name("t")> const &time,
        Prm<Timestamp, Name("ts")> const &ts)
{
    // ...
}
```
Call handler:
```bash
curl "http://host:port/path/hadler?d=2018.04.22&t=14:55:33&ts=2018.04.22%2014:55:33"
```

## ParamPack
The ParamPack class, intended for retrieve typed parameters from a URLs query, for example, as a reflectable user-defined data structure. This class can be used as an alternative way to use the Prm class with complex types.
```cpp
struct Phones
{
    std::string name;
    boost::optional<std::list<std::string>> phones;
};

// Add information for reflection

void AnyHandler(ParamPack<Phones> const &data)
{
    if (!data)
        return;
    auto const &info = data.Get();
    MIF_LOG(Info) << "Name: " << info.name;
    if (!info.phones)
        return;
    for (auto const &i : info.phones.get())
        MIF_LOG(Info) << "Phone: " << I;
}
```
Call handler:
```bash
curl "http://host:port/path/hadler?name=John&phones=(212)xxx-xxx;(212)yyy-yyyy"
```
