# pratiknotortalamasi
Pratik - Not Ortalaması Hesaplayan Program
package Giris;

import java.util.Scanner;

public class Main {
	public static void main(String[] args) {
		int mat, fizik, kimya, turkce, tarih, muzik;
		Scanner inp = new Scanner(System.in);
		System.out.print("matematik notunu gir : ");
		mat = inp.nextInt();
		System.out.print("fizik notunu gir : ");
		fizik = inp.nextInt();
		System.out.print("kimya notunu gir : ");
		kimya = inp.nextInt();
		System.out.print("türkçe notunu gir : ");
		turkce = inp.nextInt();
		System.out.print("tarih notunu gir : ");
		tarih = inp.nextInt();
		System.out.print("müzik notunu gir : ");
		muzik = inp.nextInt();

		int ortalama = (mat + fizik + kimya + turkce + tarih + muzik) / 6;
		System.out.println("Öğrenicinin not ortalaması : " + ortalama);

		String durum = ortalama > 60 ? "\"Öğrenci sınıfı geçti\"" : "\"Öğrenci Sınıfta kaldı\"";

		System.out.println("Öğrencinin not ortalaması " + ortalama + " olduğu için " + durum);

	}

}
