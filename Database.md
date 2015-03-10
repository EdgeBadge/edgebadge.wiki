The database for the EdgeBadge platform relies on the widely used MYSQL database standard. Using Laravel's built-in ORM called [_Eloquent_](http://laravel.com/docs/master/eloquent) this enables quick and easy database querys without the need to get dirty by digging into the database itself. (neat, isn't it?)

## Database Model / Migrations
To illustrate the structure of the EdgeBadge Database you can download the database model [here](https://www.dropbox.com/s/vwuviwkuls39psx/EdgeBadge_DatabaseModel.pdf?dl=0).
To build the database you can easily use the database migrations located in the [database/migrations](https://github.com/EdgeBadge/edgebadge/tree/master/database/migrations) directory. Using Laravel's `artisan migrate` command, the database structure will be established with all it's relationships. Got a newer migration file? Just run `artisan migrate` again and you are done. (Sounds cool? It is.)

