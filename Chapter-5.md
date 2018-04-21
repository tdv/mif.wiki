# Web service. Additional

Now you have all the knowledge necessary to handle HTTP requests. And you are ready to learn more about creating your own real web services. In this chapter, we'll look at a great example that looks like a real web service with many functions. The example from the chapter is a little contrived, but it is very close to many of my web services that I do in my real work. Well, in the beginning it is necessary to prepare a technical assignment for the web service. It will be a web service for caching data with access control for users. The web service must:
- provide a REST-like API
- cache data
- authorize user
- provide access control for users  

The following code is not simple, but in the future it will give more opportunities to create your own real web services.  
Project structure:
cache_service  
    |--src  
        |--data  
            |--meta  
      |--api.h  
      |--common.h  
    |--api.h  
    |--common.h  
  |--id  
    |--service.h  
  |--interface  
    |--iadmin.h  
    |--iauth.h  
    |--iacach.h  
  |--service  
    |--handler  
      |--base.h  
      |--base.cpp  
      |--admin.cpp  
      |--auth.cpp  
      |--cache.cpp  
    |--data_facade.cpp  
  |--version  
    |--version.h.in  
  |--exception.cpp  
  |--main.cpp  

// todo: