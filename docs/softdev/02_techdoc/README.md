# Продавница рачунарске опреме

## Опис пројекта

У оквиру овог пројекта развија се софтвер за **Продавницу рачунарске опреме**.
Доступна **хардверска инфраструктура** за реализацију овог пројекта приказана
је у **дијаграму размештаја**. Потом је приказан **класни дијаграм** који
приказује од којих се класа састоји софтвер, које податке те класе садрже, које
операције могу да извршавају и на који начин су међусобно повезане. На крају је
дат код у **програмску језику C#** (*без имплементације у методама*).

## Дијаграм размештаја

```mermaid
architecture-beta
    group klijent(internet)[Windows PC]
    group server(server)[Windows Server]
    group baza(database)[Database Server]

    service klijentApp(internet)[Client] in klijent
    service aplikacija(server)[Application Server] in server
    service sqlServer(database)[Microsoft SQL Server] in baza

    klijentApp:R --> L:aplikacija
    aplikacija:R --> L:sqlServer
```

## Класни дијаграм

```mermaid
classDiagram
    class Proizvodjac {
        -int id
        -string naziv
        -string drzava
        +PrikaziPodatke() void
    }
    class Proizvod {
        -int id
        -string naziv
        -Proizvodjac proizvodjac
        -double cena
        -int kolicinaNaStanju
        +PrikaziPodatke() void
    }
    class Osoba {
        #string ime
        #string prezime
        #int godinaRodjenja
        +PrikaziPodatke() void
    }
    class Kupac {
        -string brojTelefona
        -List~Racun~ racuni
        +PromeniBrojTelefona(string brojTelefona) void
    }
    class Prodavac {
        -double plata
        +PromeniPlatu(double plata) void
    }
    class Racun {
        -int id
        -DateTime datum
        -Kupac kupac
        -Prodavac prodavac
        -List~Proizvod~ stavke
        +DodajStavku(Proizvod proizvod) void
        +PrikaziUkupno() void
    }
    class Prodavnica {
        -List~Proizvod~ proizvodi
        -List~Racun~ racuni
        +DodajProizvod(Proizvod proizvod) void
        +PrikaziSveProizvode() void
        +ProdajProizvod(Kupac kupac, Prodavac prodavac, Proizvod proizvod) void
    }

    %% Наслеђивање
    Osoba <|-- Kupac
    Osoba <|-- Prodavac

    %% Асоцијација
    Proizvod --> "1" Proizvodjac
    Racun --> "1" Kupac
    Racun --> "1" Prodavac
    Kupac --> "0..*" Racun

    %% Агрегација / композиција
    Racun o-- "1..*" Proizvod
    Prodavnica o-- "0..*" Proizvod
    Prodavnica *-- "0..*" Racun
```

## Програмски код

```cs
using System;
using System.Collections.Generic;

namespace ProdavnicaRacunarskeOpreme
{
    class Proizvodjac
    {
        private int id;
        private string naziv;
        private string drzava;
        public void PrikaziPodatke() { }
    }
    class Proizvod
    {
        private int id;
        private string naziv;
        private Proizvodjac proizvodjac;
        private double cena;
        private int kolicinaNaStanju;
        public void PrikaziPodatke() { }
    }
    class Osoba
    {
        protected string ime;
        protected string prezime;
        protected int godinaRodjenja;
        public void PrikaziPodatke() { }
    }
    class Kupac : Osoba
    {
        private string brojTelefona;
        private List<Racun> racuni = new List<Racun>();
        public void PromeniBrojTelefona(string brojTelefona) { }
    }
    class Prodavac : Osoba
    {
        private double plata;
        public void PromeniPlatu(double plata) { }
    }
    class Racun
    {
        private int id;
        private DateTime datum;
        private Kupac kupac;
        private Prodavac prodavac;
        private List<Proizvod> stavke = new List<Proizvod>();
        public void DodajStavku(Proizvod proizvod) { }
        public void PrikaziUkupno() { }
    }
    class Prodavnica
    {
        private List<Proizvod> proizvodi = new List<Proizvod>();
        private List<Racun> racuni = new List<Racun>();

        public void DodajProizvod(Proizvod proizvod) { }
        public void PrikaziSveProizvode() { }
        public void ProdajProizvod(Kupac kupac, Prodavac prodavac, Proizvod proizvod) { }
    }
    class Program
    {
        static void Main() { }
    }
}
```

## Развојни тим

Презиме и име: Петар Петровић

Одељење: Техничар информационих технологија, III2

Датум: 18.12.2026.
