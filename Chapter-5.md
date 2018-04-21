# Web service. Additional

Now you have all the knowledge necessary to handle HTTP requests. And you are ready to learn more about creating your own real web services. In this chapter, we'll look at a great example that looks like a real web service with many functions. The example from the chapter is a little contrived, but it is very close to many of my web services that I do in my real work. Well, in the beginning it is necessary to prepare a technical assignment for the web service. It will be a web service for caching data with access control for users. The web service must:
- provide a REST-like API
- cache data
- authorize user
- provide access control for users  

The following code is not simple, but in the future it will give more opportunities to create your own real web services.  
Project structure:  
src  
|--data  
|----meta  
|--id  
|--interface  
|--service  
|----handler  
|--version  

The src folder contains common files, such as main.cpp and some others and subfolders with some included and source files. Subfolders:  
- data - included files with user-defined data structures
- data/meta - additional meta-information for reflecting user data
- id - the services identifiers
- interface - user-defined interfaces
- services - implementations of user-defined interfaces
- ssrvice/handler - web service handlers
- version - version information  
User-defined common structures:
```cpp
// data/common.h
namespace CacheService
{
    namespace Data
    {

        using ID = std::string;
        using IDs = std::set<ID>;
        using StringMap = std::map<std::string, std::string>;
        using Timestamp = boost::posix_time::ptime;

        enum class Role
        {
            Admin,
            User
        };

        using Roles = std::set<Role>;

        struct Profile
        {
            std::string login;
            std::string password;
            std::string name;
            Roles roles;
            IDs buckets;
        };

        struct Session
        {
            ID id;
            Timestamp expires;
        };

    }   // namespace Data
}   // namespace CacheService

```
```cpp
// data/api.h
namespace CacheService
{
    namespace Data
    {
        namespace Api
        {
            namespace Response
            {

                struct Status
                {
                    std::int32_t code = 0;
                    std::string message;
                };

                struct Info
                {
                    std::string service;
                    std::string node;
                    std::string timestamp;
                    Status status;
                };

                struct Header
                {
                    Info meta;
                };

                struct Id
                {
                    Info meta;
                    ID data;
                };

                struct Data
                {
                    Info meta;
                    std::string data;
                };

                struct BucketKeys
                {
                    Info meta;
                    std::map<ID, IDs> data;
                };

                struct Profile
                {
                    Info meta;
                    CacheService::Data::Profile data;
                };

                struct ProfilesList
                {
                    Info meta;
                    StringMap data;
                };

            }   // namespace Response
        }   // namespace Api
    }   // namespace Data
}   // namespace CacheService
```
To use reflection, we need to add metainformation to user-defined structures  
```cpp
// data/meta/common.h
namespace CacheService
{
    namespace Data
    {
        namespace Meta
        {

            MIF_REFLECT_BEGIN(Role)
                MIF_REFLECT_FIELD(Admin)
                MIF_REFLECT_FIELD(User)
            MIF_REFLECT_END()

            MIF_REFLECT_BEGIN(Profile)
                MIF_REFLECT_FIELD(login)
                MIF_REFLECT_FIELD(password)
                MIF_REFLECT_FIELD(name)
                MIF_REFLECT_FIELD(roles)
                MIF_REFLECT_FIELD(buckets)
            MIF_REFLECT_END()

        }   // namespace Meta
    }   // namespace Data
}   // namespace CacheService

MIF_REGISTER_REFLECTED_TYPE(CacheService::Data::Meta::Role)
MIF_REGISTER_REFLECTED_TYPE(CacheService::Data::Meta::Profile)
```
For api.h, everything is done as for common.h  

In the previous chapters, I said that the web service and the MIF service are not equivalent. A service is an implementation of a user-defined interface, such as an abstract data structure in the C++ style, and all implementations must have a unique identifier. The id/service.h file contains these identifiers. To create unique identifiers that are independent of the position in the enums, we can use CRC32 from a some string.  
```cpp
namespace CacheService
{
    namespace Id
    {

        enum
        {
            DataFacade = Mif::Common::Crc32("CacheService.Id.DataFacade"),
            Auth = Mif::Common::Crc32("CacheService.Id.Auth"),
            Admin = Mif::Common::Crc32("CacheService.Id.Admin"),
            Cache = Mif::Common::Crc32("CacheService.Id.Cache")
        };

    }   // namespace Id
}   // namespace CacheService
```
Please take a look at the following code. This is the interface definition
```cpp
namespace CacheService
{

    struct IAdmin
        : public Mif::Service::Inherit<Mif::Service::IService>
    {
        virtual Data::StringMap GetProfilesList() const = 0;
        virtual Data::Profile GetProfile(std::string const &login) const = 0;
        virtual void SetProfile(Data::Profile const &profile) = 0;
        virtual void RemoveProfile(std::string const &login) = 0;
    };

    using IAdminPtr = Mif::Service::TServicePtr<IAdmin>;

}   // namespace CacheService
```
Other interfaces of the service are similar to this one. Each implementation can implement one or more interfaces. The most interesting the Data Facade class, which implements the interfaces. Below you will see this class. All implementations of methods will be omitted, the class contains only method definitionsю
```cpp
namespace CacheService
{
    namespace Detail
    {
        namespace
        {

            class DataFacade
                : public Mif::Service::Inherit
                    <
                        IAuth, IAdmin, ICache
                    >
            {
            public:
                DataFacade(Mif::Application::IConfigPtr config)
                {
                    if (!config)
                        throw std::invalid_argument{"DataFacade. No config."};
                    // ...
                }

            private:
                //IAuth
                virtual Data::Session Login(std::string const &login, std::string const &password) override final
                {
                    // ...
                }

                virtual void Logout(Data::ID const &session) override final
                {
                    // ...
                }

                virtual Data::Profile GetSessionProfile(Data::ID const &session) const override final
                {
                    // ...
                }

                //IAdmin
                virtual Data::StringMap GetProfilesList() const override final
                {
                    // ...
                }

                virtual Data::Profile GetProfile(std::string const &login) const override final
                {
                    // ...
                }

                virtual void SetProfile(Data::Profile const &profile) override final
                {
                    // ...
                }

                virtual void RemoveProfile(std::string const &login) override final
                {
                    // ...
                }

                // ICache
                virtual std::map<Data::ID, Data::IDs> ListBucketKeys(Data::IDs const &buckets) const override final
                {
                    // ...
                }

                virtual std::string GetData(Data::ID const &bucket, Data::ID const &key) const override final
                {
                    // ...
                }

                virtual void SetData(Data::ID const &bucket, Data::ID const &key,
                        std::string const &data) override final
                {
                    // ...
                }

                virtual void RemoveData(Data::ID const &bucket, Data::ID const &key) override final
                {
                    // ...
                }
            };

        }   // namespace
    }   // namespace Detail
}   // namespace CacheService

MIF_SERVICE_CREATOR
(
    ::CacheService::Id::DataFacade,
    ::CacheService::Detail::DataFacade,
    Mif::Application::IConfigPtr
)
```
At the end of the code, you saw a strange macro. This is the definition of the service creator. The entry point to the service. All included files with interfaces contain only service definitions. But many implementations can only be contained in cpp files. This allows you to make a more independent implementation code with deeper encapsulation and reduce compilation time.  
The MIF_SERVICE_CREATOR macro takes two required parameters and can take several optional parameters passed to the constructor class. The required parameters are the implementation identifier and the implementation itself. The DataFacade class as an optional parameter takes an smart pointer to configuration.  
// TODO: