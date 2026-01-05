#include <iostream>
using namespace std;

// Fungsi untuk menampilkan daftar kereta
void tampilKereta(string namaKereta[], int harga[]) {
    cout << "\nDaftar Kereta:\n";
    for(int i = 0; i < 3; i++) {
        cout << i + 1 << ". " << namaKereta[i]
             << " - Rp " << harga[i] << endl;
    }
}

// Fungsi untuk menghitung diskon
float hitungDiskon(int jumlah, float total) {
    float diskon = 0;

    if(jumlah >= 5) {
        diskon = 0.20 * total;
    } else if(jumlah >= 3) {
        diskon = 0.10 * total;
    }

    return diskon;
}

// Fungsi untuk menampilkan struk pembayaran
void tampilStruk(string nama, int harga, int jumlah, float total, float diskon, float bayar) {
    cout << "\n========== STRUK PEMBAYARAN ==========\n";
    cout << "Kereta        : " << nama << endl;
    cout << "Harga Tiket   : Rp " << harga << endl;
    cout << "Jumlah Tiket  : " << jumlah << endl;
    cout << "Total Harga   : Rp " << total << endl;
    cout << "Diskon        : Rp " << diskon << endl;
    cout << "Total Bayar   : Rp " << bayar << endl;
    cout << "=====================================\n";
}

int main() {
    string namaKereta[3] = {"Argo Bromo", "Taksaka", "Matarmaja"};
    int harga[3] = {250000, 200000, 150000};
    int pilih, jumlah;
    float total, diskon, bayar;

    cout << "====================================\n";
    cout << "   PROGRAM PENJUALAN TIKET KERETA API\n";
    cout << "====================================\n";

    // Memanggil fungsi tampilKereta
    tampilKereta(namaKereta, harga);

    cout << "\nPilih Kereta (1-3): ";
    cin >> pilih;

    cout << "Jumlah Tiket: ";
    cin >> jumlah;

    total = harga[pilih - 1] * jumlah;

    // Memanggil fungsi hitungDiskon
    diskon = hitungDiskon(jumlah, total);

    bayar = total - diskon;

    // Memanggil fungsi tampilStruk
    tampilStruk(namaKereta[pilih - 1], harga[pilih - 1], jumlah, total, diskon, bayar);

    return 0;
}# oop-ticketing-system-cpp
Sistem penjualan tiket kereta api berbasis Object Oriented Programming (OOP) menggunakan bahasa C++. Proyek ini mengelola data kereta, jadwal, penumpang, dan transaksi tiket sebagai implementasi konsep OOP.
