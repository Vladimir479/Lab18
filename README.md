# Lab18
#include <stdio.h>
#include <string.h>

// Структура для музыкального альбома
struct MusicAlbum {
    char title[100];
    int releaseYear;
    char style[50];
    int trackCount;
    int durationMinutes; // продолжительность в минутах
};

int main() {
    // Создание структуры
    struct MusicAlbum album;
    
    // Заполнение полей структуры
    strcpy(album.title, "The Dark Side of the Moon");
    album.releaseYear = 1973;
    strcpy(album.style, "Progressive Rock");
    album.trackCount = 10;
    album.durationMinutes = 43;
    
    // Вывод информации об альбоме
    printf("Информация о музыкальном альбоме:\n");
    printf("==================================\n");
    printf("Название: %s\n", album.title);
    printf("Год выпуска: %d\n", album.releaseYear);
    printf("Стиль: %s\n", album.style);
    printf("Количество треков: %d\n", album.trackCount);
    printf("Продолжительность звучания: %d минут\n", album.durationMinutes);
    
    return 0;
}
