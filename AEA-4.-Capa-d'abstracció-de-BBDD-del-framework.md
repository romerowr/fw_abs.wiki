# CLASE MODEL DE SYS

Aquesta es la clase del directori sys que s'utilitzara en el directori app (sistema --> aplicacio) amb l'objectiu que en tots els diferents models (app/models), com pot ser al model del futur home (mhome), s'implementi amb un use(si es te el autoload y namespaces) o amb requires. La idea es, que al implementar aquesta clase, es puguin usar unes diferents funcions/metodes especifics. 

Abans de explicar les funcions tenim que tenir en compte...

Unes variables protected: $db i $stmt (base de dades y el "statement")

Y variables public: 

$pagination (per defecte sera false)
$limit (el limite)
$page (numero actual de la pagina)
$total (numero de records)
$npages (numero de paginas)

Despres d'això, les funcions son les següents:

# query (per fer consultes preparades): 
Quan es truqui aquesta funció desde un model, el seu objectiu es que es fiqui una sentencia sql ($query) y amb el prepare() es prepari a la base de dades ($this->db->prepare()) mitjançant $this->stmt on es guardara.

# bind (per lligar paràmetres de consultes prepareades)  bind($param,$value,$type=null): 
Que el que fa és un bindValue($param,$value,$type), i depenent del tipus de valor li assigna la constant PDO::PARAM_X corresponent. En cas de INT aquesta X seria INT, en cas de boolean seria BOOL, en cas de que fos NULL seria NULL i per defecte seria STR.

# execute:
Executa la sentència ($stmt) i retorna el resultat. Aquesta funcio efectua el que hi hagi dins de stmt (podria ser una sentencia de la funcio query per exemple).

# resultSet:
Extreu l'array de resultats de la sentència executada, utilitza per tant un $this->stmt->fetchAll(PDO::FETCH_ASSOC) 

# single():
És un result però amb una única incidència. En comptes de la funcio fetchAll, s'utilitza la funció fetch.

# rowCount():
Retorna el valor de fileres afectades després d'un INSERT, UPDATE. o DELETE. Conta totes les rows actuals.

# lastInsertId(): 
Retorna l'ultim ID com a string, de l'últim INSERT.

# Control de transacciions:
## beginTransaction(), endTransaction() i cancelTransactio():
Començament de la transaction, final y cancelació.
## debugDumpParams(): 
Fa un return per depurar sentències preaparades: $this->stmt->debugDumpParams(); 