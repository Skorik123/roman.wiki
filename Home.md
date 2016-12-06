Welcome to the roman wiki!

1
2
3
4
5
6
Shaver [] shavers = new Shaver[2];
shavers[0] = new Shaver(3);
shavers[1] = new ShaverWithTrimmer(3);
for (Shaver s: shavers){
    s.shave(0);
}