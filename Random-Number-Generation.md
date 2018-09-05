public class generate {
public static void main(String[] args){

generateMyNumber();


}
public static void generateMyNumber()
{
String aNumber = "";
for(int i=0 ; i<20; i++){
    aNumber+="ABCDEF1234567890";
    int n=0;
n= (int)((Math.random() * 90)+10);
aNumber+=String.valueOf(n);  
System.out.println((aNumber));
aNumber="";
    
}
}
}
