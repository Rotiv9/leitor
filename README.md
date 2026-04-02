
const fs = require("fs");
const path = require("path");
const { isArgumentsObject } = require("util/types");


const nomeArquivo = "brazcuba.txt"; // Nome do arquivo

// Caminho completo do arquivo
const caminhoArquivo = path.join(__dirname, nomeArquivo);


try {
    // Lê o arquivo
    const conteudo = fs.readFileSync(caminhoArquivo, "utf-8");

    // Separa por linhas
    const linhas = conteudo.split(/\r?\n/);

    console.log("Nº de linhas:", linhas.length);
    console.log("Primeira linha:", linhas[0]);
    console.log("");

    // Palavra que será buscada
    argumentos = process.argv.slice(2);
    const palavraBuscada = argumentos.join(" ");
    console.log("A palavra buscada foi:", palavraBuscada);
    console.log("");
    let quantas = 0;

    // Percorre cada linha
    for (let linha of linhas) {

        // Remove pontuação e coloca em minúsculo
        let linhaTratada = linha
            .toLowerCase()
            .replace(/[.,!?;:()"]/g, "");

        // Divide em palavras
        let palavras = linhaTratada.split(/\s+/);

        // Verifica cada palavra
        for (let palavra of palavras) {
            if (palavra == palavraBuscada) {
                console.log("Encontrado na linha:", linha);
                quantas++;
            }
        }
    }

    console.log("");
    console.log("Total de ocorrências:", quantas);

} catch (erro) {
    console.error("Erro ao ler o arquivo:", erro.message);
}
