# Припрема за контролни задатак

## Microsoft SQL Server Management Studio

- Пријави се у SSMS
- У `Databases` треба да буде инсталирана база података `Northwind`. Ако није,
инсталирај је по овом упутству:
[Креирање базе података за вежбе](https://petlja.org/sr-Latn-RS/kurs/17965/5/10528)
- У SSMS отвори фолдер `Northwind`/`Programmability`/`Stored Procedures`, па десним
кликом одабери `Stored Procedure` - треба да креираш 3 ускладиштене процедуре.

Ускладиштене процедуре за:

- **додавање** нових података:

```sql
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROCEDURE kontrolni_Dodaj
    @CompanyName NVARCHAR(40),
    @Phone NVARCHAR(24)
AS
BEGIN
    SET NOCOUNT ON;
    INSERT INTO Shippers (CompanyName, Phone)
    VALUES (@CompanyName, @Phone);
    SELECT SCOPE_IDENTITY();
END
GO
```

- **измену** постојећих података:

```sql
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROCEDURE kontrolni_Izmeni
    @ShipperID INT,
    @CompanyName NVARCHAR(40),
    @Phone NVARCHAR(24)
AS
BEGIN
    UPDATE Shippers
    SET 
        CompanyName = @CompanyName,
        Phone = @Phone
    WHERE 
        ShipperID = @ShipperID;
END
GO
```

- **брисање** постојећих података:

```sql
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROCEDURE kontrolni_Obrisi
    @ShipperID INT
AS
BEGIN
    DELETE FROM Shippers
    WHERE ShipperID = @ShipperID;
END
GO
```

## Visual Studio

- Креирај Windows Forms App (.NET Framework) пројекат.
- Провери да ли постоји конекција ка Northwind бази података - у менију
`View` одабери `Server Explorer` па види да ли је активна конекција у Data
Connections под називом `imeracunara\sqlexpress.Northwind.dbo` - ако није,
десним кликом на конекцију одабери `Refresh`.
- У `Solution Explorer`, десним кликом на `References` одабери `Add Reference`,
штиклирај `System.Configuration` и клики `OK`.
- У `Solution Explorer`, одабери `App.config` фајл и унеси податке о
конекционом стрингу:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <connectionStrings>
    <add name="NorthwindCS"
        connectionString="Data Source=LOCALHOST\SQLEXPRESS;Initial Catalog=Northwind;Integrated Security=True"
        providerName="System.Data.SqlClient" />
    </connectionStrings>
    <startup> 
        <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.8" />
    </startup>
</configuration>
```

- У `Solution Explorer` додај нову класу - десним кликом на име пројекта
одабери `Add`/`Class` и креирај класу `Konekcija.cs`:

```cs
using System.Configuration;

namespace grupa1_Kontrolni
{
    internal class Konekcija
    {
        public static string ConnString
        {
            get
            {
                return ConfigurationManager.ConnectionStrings["NorthwindCS"].ConnectionString;
            }
        }
    }
}
```

- У `Solution Explorer` додај нову класу - десним кликом на име пројекта
одабери `Add`/`Class` и креирај класу `Prevoznik.cs`:

```cs
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.SqlClient;

namespace grupa1_Kontrolni
{
    internal class Prevoznik
    {
        public int ShipperID { get; set; }
        public string CompanyName { get; set; }
        public string Phone { get; set; }

        public static List<Prevoznik> UcitajSve()
        {
            List<Prevoznik> prevoznici = new List<Prevoznik>(); // Kreiraj listu
            using (SqlConnection con = new SqlConnection(Konekcija.ConnString)) // Kreiraj konekciju
            using (SqlCommand cmd = con.CreateCommand()) // Kreiraj komandu
            {
                cmd.CommandText = "SELECT * FROM Shippers"; // Komanda je ovaj SQL upit
                SqlDataAdapter da = new SqlDataAdapter(cmd); // Kreiraj data adapter
                DataTable dt = new DataTable(); // kreiraj data tabelu
                da.Fill(dt); // data adapter popunjava data tabelu
                foreach (DataRow dr in dt.Rows) // za svaki red iz tabele
                {
                    Prevoznik p = new Prevoznik(); // kreiraj prevoznika
                    p.ShipperID = Convert.ToInt32(dr["ShipperID"]); // procitaj ID prevoznika
                    p.CompanyName = dr["CompanyName"].ToString(); // procitaj ime kompanije
                    p.Phone = dr["Phone"].ToString(); // procitaj telefon
                    prevoznici.Add(p); // dodaj prevoznika na listu
                }
            }
            return prevoznici; // vrati listu svih prevoznika
        }

        public static int Dodaj(string companyName, string phone)
        {
            using (SqlConnection con = new SqlConnection(Konekcija.ConnString)) // kreiraj konekciju
            using (SqlCommand cmd = con.CreateCommand()) // kreiraj komandu
            {
                cmd.CommandText = "kontrolni_Dodaj"; // komanda je u 
                cmd.CommandType = CommandType.StoredProcedure; // ovoj uskladistenoj proceduri
                cmd.Parameters.AddWithValue("@CompanyName", companyName); // posalji ime kompanije
                cmd.Parameters.AddWithValue("@Phone", phone); // posalji telefon
                con.Open(); // otvori konekciju
                object result = cmd.ExecuteScalar(); // izvrsi komandu
                return Convert.ToInt32(result); // vrati rezultat uspesnosti izvrsavanja
            }
        }

        public static bool Izmeni(int shipperId, string companyName, string phone)
        {
            using (SqlConnection con = new SqlConnection(Konekcija.ConnString)) // kreiraj konekciju
            using (SqlCommand cmd = con.CreateCommand()) // kreiraj komandu
            {
                cmd.CommandText = "kontrolni_Izmeni"; // komanda je u 
                cmd.CommandType = CommandType.StoredProcedure; // ovoj uskladistenoj proceduri
                cmd.Parameters.AddWithValue("@ShipperID", shipperId);  // posalji ID
                cmd.Parameters.AddWithValue("@CompanyName", companyName); // posalji ime kompanije
                cmd.Parameters.AddWithValue("@Phone", phone); // posalji telefon
                con.Open(); // otvori konekciju
                int rowsAffected = cmd.ExecuteNonQuery(); // izvrsi komandu
                return rowsAffected == 1; // vrati rezultat uspesnosti izvrsavanja
            }
        }

        public static bool Obrisi(int shipperId)
        {
            using (SqlConnection con = new SqlConnection(Konekcija.ConnString)) // kreiraj konekciju
            using (SqlCommand cmd = con.CreateCommand()) // kreiraj komandu
            {
                cmd.CommandText = "kontrolni_Obrisi"; // komanda je u 
                cmd.CommandType = CommandType.StoredProcedure; // ovoj uskladistenoj proceduri
                cmd.Parameters.AddWithValue("@ShipperID", shipperId); // posalji ID
                con.Open(); // otvori konekciju
                int rowsAffected = cmd.ExecuteNonQuery(); // izvrsi komandu
                return rowsAffected > 0; // vrati rezultat uspesnosti izvrsavanja
            } 
        }
    }
}
```

- Дизајнирај форму да има једну `ListView` контролу, довољан број `TextBox`
контрола и дугмад `Dodaj`, `Izmeni` и `Obriši`.
- `Form1.cs` треба да изгледа овако:

```cs
using System;
using System.Collections.Generic;
using System.Windows.Forms;

namespace grupa1_Kontrolni
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            Prikazi();
        }

        public void Prikazi()
        {
            listView1.View = View.Details;
            listView1.FullRowSelect = true;
            listView1.Items.Clear();
            listView1.Columns.Clear();
            listView1.Columns.Add("Br", 50);
            listView1.Columns.Add("Naziv", 180);
            listView1.Columns.Add("Telefon", 120);
            List<Prevoznik> prevoznici = Prevoznik.UcitajSve();
            if (prevoznici.Count > 0)
            {
                foreach (Prevoznik p in prevoznici)
                {
                    ListViewItem item = new ListViewItem(p.ShipperID.ToString());
                    item.SubItems.Add(p.CompanyName);
                    item.SubItems.Add(p.Phone);
                    listView1.Items.Add(item);
                }
            }
        }

        private void button1_Click(object sender, EventArgs e)
        {
            if (textBox1.Text != string.Empty && textBox2.Text != string.Empty)
            {
                string naziv = textBox1.Text;
                string telefon = textBox2.Text;
                int noviId = Prevoznik.Dodaj(naziv, telefon);
                if (noviId > 0)
                {
                    textBox1.Clear();
                    textBox2.Clear();
                    textBox1.Focus();
                    Prikazi();
                }
                else
                {
                    MessageBox.Show("Desila se greška. Podaci nisu sačuvani.");
                }
            }
            else
            {
                MessageBox.Show("Moras da popuniš oba polja",
                    "Greška",
                    MessageBoxButtons.OK,
                    MessageBoxIcon.Error);
            }
        }

        private void listView1_SelectedIndexChanged(object sender, EventArgs e)
        {
            if (listView1.SelectedItems.Count > 0)
            {
                ListViewItem selektovanaStavka = listView1.SelectedItems[0];
                textBox1.Text = selektovanaStavka.SubItems[1].Text;
                textBox2.Text = selektovanaStavka.SubItems[2].Text;
            }
            else
            {
                textBox1.Clear();
                textBox2.Clear();
            }
        }

        private void button2_Click(object sender, EventArgs e)
        {
            if (listView1.SelectedItems.Count > 0)
            {
                ListViewItem selektovanaStavka = listView1.SelectedItems[0];
                int id = Convert.ToInt32(selektovanaStavka.SubItems[0].Text);
                string naziv = textBox1.Text;
                string telefon = textBox2.Text;
                Prevoznik.Izmeni(id, naziv, telefon);
                textBox1.Clear();
                textBox2.Clear();
                textBox1.Focus();
                Prikazi();
            }
            else
            {
                MessageBox.Show("Moras da odabereš prevoznika",
                                "Greška",
                                MessageBoxButtons.OK,
                                MessageBoxIcon.Error);
            }
        }

        private void button3_Click(object sender, EventArgs e)
        {
            if (listView1.SelectedItems.Count > 0)
            {
                ListViewItem selektovanaStavka = listView1.SelectedItems[0];
                int id = Convert.ToInt32(selektovanaStavka.SubItems[0].Text);
                Prevoznik.Obrisi(id);
                textBox1.Clear();
                textBox2.Clear();
                textBox1.Focus();
                Prikazi();
            }
            else
            {
                MessageBox.Show("Moras da odabereš prevoznika",
                                "Greška",
                                MessageBoxButtons.OK,
                                MessageBoxIcon.Error);
            }
        }
    }
}
```
