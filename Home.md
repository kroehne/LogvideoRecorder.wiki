# Notes

## Cursor Images

```
using System;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using static System.Windows.Forms.VisualStyles.VisualStyleElement.Rebar;
using static System.Windows.Forms.VisualStyles.VisualStyleElement.ToolTip;

namespace MouseCursorToPNG
{
    public partial class MainForm : Form
    {
        public MainForm()
        { 
            this.Text = "Mouse Cursor to PNG";
            this.Size = new Size(800, 600);
            this.StartPosition = FormStartPosition.CenterScreen;

            Button saveButton = new Button()
            {
                Text = "Speichere Mauszeiger als PNGs",
                Location = new Point(10, 10),
                Size = new Size(250, 40)
            };
            saveButton.Click += SaveButton_Click;
            this.Controls.Add(saveButton);
        }

        private void SaveButton_Click(object sender, EventArgs e)
        {
            string outputPath = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.Desktop), "MouseCursors");

            if (!Directory.Exists(outputPath))
            {
                Directory.CreateDirectory(outputPath);
            }

            var cursors = new (string Name, Cursor Cursor)[]
            {
                ("AppStarting", Cursors.AppStarting),
                ("Arrow", Cursors.Arrow),
                ("Cross", Cursors.Cross),
                ("Default", Cursors.Default),
                ("IBeam", Cursors.IBeam),
                ("No", Cursors.No),
                ("SizeAll", Cursors.SizeAll),
                ("SizeNESW", Cursors.SizeNESW),
                ("SizeNS", Cursors.SizeNS),
                ("SizeNWSE", Cursors.SizeNWSE),
                ("SizeWE", Cursors.SizeWE),
                ("UpArrow", Cursors.UpArrow),
                ("Wait", Cursors.WaitCursor),
                ("Help", Cursors.Help), 
                ("HSplit", Cursors.HSplit),
                ("VSplit", Cursors.VSplit),
                ("NoMove2D", Cursors.NoMove2D),
                ("NoMoveHoriz", Cursors.NoMoveHoriz),
                ("NoMoveVert", Cursors.NoMoveVert),
                ("PanEast", Cursors.PanEast),
                ("PanNE", Cursors.PanNE),
                ("PanNorth", Cursors.PanNorth),
                ("PanNW", Cursors.PanNW),
                ("PanSE", Cursors.PanSE),
                ("PanSouth", Cursors.PanSouth),
                ("PanSW", Cursors.PanSW),
                ("PanWest", Cursors.PanWest),
                ("Hand", Cursors.Hand)
            };

            foreach (var cursor in cursors)
            {
                string filePath = Path.Combine(outputPath, $"{cursor.Name}.png");
                SaveCursorAsPng(cursor.Cursor, filePath, 64, 64);
            }

            MessageBox.Show($"Mauszeiger wurden erfolgreich im Ordner '{outputPath}' gespeichert.", "Fertig", MessageBoxButtons.OK, MessageBoxIcon.Information);
        }
          
        private void SaveCursorAsPng(Cursor cursor, string filePath, int width, int height)
        {
            using (Bitmap bitmap = new Bitmap(width, height))
            {
                using (Graphics g = Graphics.FromImage(bitmap))
                { 
                    g.Clear(Color.Transparent); 
                    g.InterpolationMode = System.Drawing.Drawing2D.InterpolationMode.HighQualityBicubic;
                    Bitmap cursorBitmap = ConvertCursorToBitmap(cursor);
                    g.DrawImage(cursorBitmap, new Rectangle(0, 0, width, height));
                }
                bitmap.Save(filePath, System.Drawing.Imaging.ImageFormat.Png);
            }
        }
         
        private Bitmap ConvertCursorToBitmap(Cursor cursor)
        {
            // Erstelle ein leeres Bitmap, das so groß ist wie der Cursor
            Bitmap bitmap = new Bitmap(cursor.Size.Width, cursor.Size.Height);
            using (Graphics g = Graphics.FromImage(bitmap))
            {
                // Hintergrund transparent machen
                g.Clear(Color.Transparent);
                // Cursor in der vollen Originalgröße zeichnen
                cursor.Draw(g, new Rectangle(0, 0, cursor.Size.Width, cursor.Size.Height));
            }
            return bitmap;
        }

        [STAThread]
        public static void Main()
        {
            Application.EnableVisualStyles();
            Application.SetCompatibleTextRenderingDefault(false);
            Application.Run(new MainForm());
        }
    }
}
```