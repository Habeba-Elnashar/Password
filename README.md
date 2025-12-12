# Password
package password;

import java.util.*;

public class pass {
	
    public static void main(String[] args) {
        Scanner sc=new Scanner(System.in);
        while(true){
        		System.out.println("--------------------------------");
	        System.out.println("1. Check Password");
	        System.out.println("2. Generate Password");
	        System.out.println("3. Exit");
	        System.out.println("--------------------------------");
	        int choice=sc.nextInt();
	        sc.nextLine();
	        switch(choice){
		       case 1:
			       int score=0;
				   do{
					   System.out.print("Enter your password: ");
				       String password = sc.nextLine();
					   if(password.trim().length() == 0) {
						   System.out.println("Password cannot be empty\nTry again");            
						   continue;}			
					   score = check(password);
					   if (score >= 8) {
						   System.out.println("Password is strong");}			
					   else if (score >= 5) {
						   System.out.println("Password is medium");
						   Missing(password);
						   break;}			
					   else {
						   System.out.println("Password is weak");
						   Missing(password);
						   break;} 
				   }while(score<5);
				   break;	
		       case 2:
			    	   System.out.println("Enter length of Password : ");
			    	   int length=sc.nextInt();
			       while (length < 8) {
				       System.err.println(" Error: Minimum password length");
				       System.out.println("Enter correct length : ");
				       length=sc.nextInt();
			       }
			       System.out.println( "The Generated Password is : "+generatePassword(length));
			       break;
		       case 3:
			    	   System.out.println("Good Byee");
			       System.exit(0);
		       default:
			       System.out.println("enter choise again");
			       choice=sc.nextInt(); 
	        	}
        }  
    }
    public static String generatePassword(int length) {
      String upper = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
      String lower = "abcdefghijklmnopqrstuvwxyz";
      String numbers = "0123456789";
      String symbols = "!@#$%^&*()-_=+[]{};:,.<>?/";
      String all = upper + lower + numbers + symbols;
      Random rand = new Random();
      char[] passwordArr = new char[length];
      passwordArr[0] = upper.charAt(rand.nextInt(upper.length()));
      passwordArr[1] = lower.charAt(rand.nextInt(lower.length()));
      passwordArr[2] = numbers.charAt(rand.nextInt(numbers.length()));
      passwordArr[3] = symbols.charAt(rand.nextInt(symbols.length()));
      for (int i = 4; i < length; i++) {
          passwordArr[i] = all.charAt(rand.nextInt(all.length()));
      }
      // -------------------------------
      //  Shuffle
      // -------------------------------
      for (int i = passwordArr.length - 1; i >= 0; i--) {
          int j = rand.nextInt(i + 1);
          char temp = passwordArr[i];
          passwordArr[i] = passwordArr[j];
          passwordArr[j]=temp;}
      String finalpassword="";
      for(int i=0;i<passwordArr.length;i++){
        finalpassword= finalpassword+passwordArr[i];}
      return finalpassword;
      }
    	 //count upper letters
	 public static int countUppercase(String password) {
		int count_up = 0;
		for(int i=0; i<password.length(); i++) {
			char c = password.charAt(i);
			if(Character.isUpperCase(c)) {
				count_up++;
			}
		}
		return count_up;
		}
	 //count lower letters
	 public static int countLowercase(String password) {
		int count_low = 0;
		for(int i=0; i<password.length(); i++) {
			char c = password.charAt(i);
			if(Character.isLowerCase(c)) {
				count_low++;
			}
		}
		return count_low;
		}
	 //count numbers
	 public static int countNumbers(String password) {
		int count_num = 0;
		for(int i=0; i<password.length(); i++) {
			char c = password.charAt(i);
			if(Character.isDigit(c)) {
				count_num++;
			}
		}
		return count_num;
		}
	 //count symbols
	 public static int countSymbols(String password) {
		int count_sym = 0;
		for(int i=0; i<password.length(); i++) {
			char c = password.charAt(i);
			if(!(Character.isLetterOrDigit(c))) {
				count_sym++;
			}
		}
		return count_sym;
		}
	 //check password
	 public static int check(String password) {
		int score = 0;
		int up = countUppercase(password); 
		int low = countLowercase(password);
		int num = countNumbers(password);
		int sym = countSymbols(password);
		if(password.length() == 0) {
			return 0;
		}
		if (password.length() >= 8){
			score += 3;
			if(up > 0){
				score += 2;
			}
			if(low > 0) {
				score += 2;
			}
			if(num > 0) {
				score += 2;
			}
			if(sym > 0) {
				score += 1;
			}
		}
		return score;
		}
	 // explain missing in password
	 public static void Missing(String password) {
		if(password.length() < 8) {
			System.out.println("password must be at least 8 characters");
		}
		if(countUppercase(password) == 0) {
			System.out.println("password must include upper letters");
		}
		if(countLowercase(password) == 0) {
			System.out.println("password must include lower letters");
		}
		if(countNumbers(password) == 0) {
			System.out.println("password must include numbers");
		}
		if(countSymbols(password) == 0) {
			System.out.println("password must include symbols");
		}  }
}
