This framework has a sleek routing system which has support for the following HTTP verbs namely, GET, POST, PUT,PATCH and DELETE. It also has support for dynamic routing e.g /test/{id} where the value of id can be anything.


***

**public static function get(string $url,  $controllerDatas)**

This method is used for making GET requests, it can be accessed in the following ways,

                 use App\Systems\Router;

                 use App\Systems\Request;  

                 Router::get('/','HomeController@index');
                 
                 OR 
                 
                 Router::get('/',function(){
                     echo "I am here";
                 });
                 
                 OR
                 
                 Router::get('/demo/{id}',function(Request $request){
                       echo $request->get('id');
                 });


***
