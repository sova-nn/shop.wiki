1. Добавлены моки по товарам в папке app/mocks. 
2. Добавлены комментарии в app.js для запуска приложения без mongojs.
3. Применены встроенные пайпы uppercase и currency в cart-list.component.html.
4. Метод getProducts() сервиса ProductService возвращает observable, добавлен пайп async на получение товаров.
5. Создан пайп OrderByPipe для сортировки массива объектов товаров карты. Пайп принимает массив, поле для фильтрации и флаг для порядка сортировки.
6. Пайп OrderByPipe задекларирован в SharedModule и добавлен в exports.
7. Из SharedModule экспортированы CommonModule, FormsModule.
![](https://github.com/sova-nn/shop/blob/master/wiki_images/Task-4.gif)