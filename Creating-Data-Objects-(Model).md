When we want to get information from the database in our application, we create a file that is modeled after an entity in our database. This file is responsible for creating, reading, updating, and deleting [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) tuples related to this entity (this includes 1 to M relationships).

## Creating a model
> **Prior assumptions:** I am assuming that you have a table named `employees` in your database and that you have entered the correct info in `app/core/database/db_config.ini`([See here](https://github.com/stevau5/Comp353Project/wiki/Getting-Started))

We will create a model for `employees` table. Create the file: `app/models/m_employee.php` and add the following:
```php
<?php
// require the Model base class
require_once __DIR__.'/../core/model.php';

class EmployeeModel extends Model
{
    private $table_name = 'employees';

    public $id;
    public $name;
    
    // constructor
    public function __construct()
    {
        // if there is no connection (Model::$db == null), then call connect() in Model
        if(!Model::$db)
            $this->connect();
    }

    // function to read all employees tuples into an associative array
    public function readAll()
    {
        // create the query
        $query = 'SELECT * FROM ' . $this->table_name;

        $rows = [];
        // test the query against the db, if it fails $stmt will be falsy, if not then we can get the data
        if($stmt = Model::$db->query($query))
            $rows = $stmt->fetchAll(PDO::FETCH_ASSOC);

        return $rows;
    }
}
?>
```
You can add more functions to do more/different CRUD operations. For more information, please see:
- [PDO](http://php.net/manual/en/book.pdo.php) - for more info on how to use PHP Data Objects.

Now that we have this class that can read this data how do we link it with our app? The answer is simple, take a look at:
- [[Creating Web Services|Creating-Web-Services]]