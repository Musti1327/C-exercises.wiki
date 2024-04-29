Welcome to the C-exercises wiki!

i denne repository ville jeg forklarer hvad de forskellige linjer gør som jeg skal kunne huske

min C# kode ser således ud 

`namespace Basic_exercises
{
    public class publicBil
    {
        private int _aargang;
        public int Aargang
        {
            get { return _aargang; }
            set { _aargang = value; }
        }
        public decimal pris()
        {
            return 100000m;
            
        }
    }
}

private int _aargang;: Dette er en privat medlemvariabel, der holder værdien af bilens årgang. Variablen er deklareret som privat, hvilket betyder, at den kun kan tilgås inden for klassen publicBil.

public int Aargang { get { return _aargang; } set { _aargang = value; } }: Dette er en offentlig egenskab (property) kaldet Aargang, som giver adgang til variablen _aargang. Den har en getter og en setter, der tillader læsning og ændring af værdien af _aargang.

public decimal pris() : publ

