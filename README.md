# codigo_variaveis-

///obj_moeda

global.pontos += 100;

///obj_flutuante_eventos

///creat

texto = "+100";
vida = 60; // tempo que o texto vai durar (1 segundo, se o jogo roda a 60fps)
vsp = -1;  // velocidade para subir

///step

y += vsp;
vida -= 1;

if (vida <= 0) {
    instance_destroy();
}

///draw

draw_set_color(c_yellow);
draw_set_halign(fa_center);
draw_text(x, y, texto);

///===objeto10===

///creat

texto = "+100!";
vida = 30; // tempo que a pontuação fica visível


///step

y -= 1; 
vida -= 1;
if (vida <= 0) instance_destroy(); 

///Draw GUI

draw_set_color(c_yellow);
draw_set_font(-1); // usa fonte padrão
draw_text(x, y, texto);

//
