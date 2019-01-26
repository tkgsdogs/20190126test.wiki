~~~
package test;

public class test04 {

	public static void main(String[] args) {
		int i = 1;
		int j = 0;

		j = ++i;
		j = i++;
		j = j--;
		System.out.println(j);
	}

}


package test;

public class test05 {

	public static void main(String[] args) {
		//
		System.out.println("helloworld");
	}

}


package test;

public class test06 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int number = 3;
		System.out.println(number);
	}

}


package test;

public class test07 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		double Pi = 3.14;
		int radius = 5;
		double result = radius * 2 * Pi;
		System.out.println(result);
	}

}


package test;

public class test08 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int no1 = 2;
		int no2 = 1;
		int sum = no1 + no2;
		int sub = no1 - no2;
		int multi = no1 * no2;
		int divi = no1 / no2;
		System.out.println("sum : " + sum);
		System.out.println("subtraction : " + sub);
		System.out.println("multiplication : " + multi);
		System.out.println("division : " + divi);

	}

}


package test;

public class test09 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int value = 3;
		if (value % 3 == 0) {
			System.out.println("value는 3의 배수입니다.");
		}
	}

}



package test;

public class test10 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int i;
		int j;
		for (i = 1; i < 101; i++) {
			if (i % 2 == 0) {
				System.out.println("짝수 : " + i);
			}
		}
		for (j = 1; j < 101; j++) {
			if (j % 2 != 0) {
				System.out.println("홀수 : " + j);
			}
		}
	}

}


package test;

public class test12 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int i;
		int j;
		for (i = 1; i < 10; i++) {
			for (j = 1; j < 10; j++) {
				System.out.println(i * j);
			}
		}
	}

}


package test;

public class test13 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int i;
		int j;
		for(i=1;i<5;i++) {
			for(j=0;j<i;j++) {
				if(i != 2) {
					System.out.print('*');
				}else {
					System.out.println("**");
				}
			}
		  if(i != 2) {
			  System.out.println("");
		  }else {
			  System.out.print("");
		  }
		}
	}

}


package test;

public class test14 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int i;
		int j;
		for (i = 1; i < 6; i++) {
			for (j = 0; j < i; j++) {
				if (i % 2 == 0) {
					System.out.println("*****");
				} else {
					System.out.println('*');
				}

			}
			System.out.println("");
		}
	}

}



package test;

public class test14 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int i;
		int j;
		for (i = 0; i < 5; i++) {
			if (i % 2 == 0) {
				System.out.println("*****");
			} else {
				System.out.println('*');
			}

		}
	}

}

~~~