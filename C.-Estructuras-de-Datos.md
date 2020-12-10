## Descripción
En relación con las estructuras de datos utilizadas se implementaron las siguientes:
***
### Binary Search Tree
Un árbol binario de búsqueda, es un árbol binario con la propiedad de que todos los elementos almacenados en el subárbol izquierdo de cualquier nodo x son menores que el elemento almacenado en x ,y todos los elementos almacenados en el subárbol derecho de x son mayores que el elemento almacenado en x.
El método que será mostrado a continuación es el encargado de la inserción de un nuevo nodo a arbol en cuestión:

` Public void insert(int data){

        NodeBST newNode = new NodeBST(data);
        if(root == null){
            root = newNode;
        }
        else{
            NodeBST aux = root;
            NodeBST dad;
            while(true){
                dad = aux;
                if(data < aux.data){
                    aux = aux.left;
                    if(aux == null){
                        dad.left = newNode;
                        return;
                    }
                }
                else{
                    aux = aux.right;
                    if(aux == null){
                        dad.right = newNode;
                        return;
                    }
                }
            }
        }
    }`  
### B Tree
La idea tras los árboles-B es que los nodos internos deben tener un número variable de nodos hijo dentro de un rango predefinido. Cuando se inserta o se elimina un dato de la estructura, la cantidad de nodos hijo varía dentro de un nodo. Para que siga manteniéndose el número de nodos dentro del rango predefinido, los nodos internos se juntan o se parten.
### AVL Tree
### Splay Tree