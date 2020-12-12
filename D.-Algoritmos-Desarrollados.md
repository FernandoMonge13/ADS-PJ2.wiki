### Comunicación

Para llegar a cabo la comunicación entre sockets de C# y Java se utilizó una clase llamada Message que funciona como recipiente de los datos a enviar a través de los sockets, ya que los atributos de esta clase se modifican para almacenar los datos que se desean enviar. Existe una versión de dicha clase (Message) tanto en Java como C# y a continuación se muestra su versión en Java:

`burh{
public class Message {

    public String tree_print;
    public int player;
    public int id;
    public int new_node;
    public int challenge; // id de challenge
    public int winCondition; // cantidad de nodos para ganar
    public boolean win; // si alguien gana
    public boolean checkeo;
    public boolean exit;
    public int winner; // quien gana}`