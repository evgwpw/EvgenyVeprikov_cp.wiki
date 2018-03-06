Первое, что приходило в голову, было сделать proxy для привязываемых объектов и перехватывать в сетторе изменение объектов, также подписаться на onchange изменяемых элементов управления. Но потом подумал нафига козе баян?

Сделал абстрактный класс Binder<T>, которому в конструктор передается привязываемый объект/интерфейс, который в свою очередь описывает свойства объекта. 

Для привязки простого свойства, как правило это строка, следует использовать метод

public BS<E>(el: E, elProp: (e: E) => any, objProp: (t: T) => any): void, пример вызова

() => inputText(t=> { binder.BS(t, x=> x.value, x=> x.LastName); t.className = bootstrapCss.form_control; }.

Для сложных свойств используется метод 

public BC<E, K>(el: E, objProp: (t: T) => any, Get: (e: E) => K, Set: (v: any) => void): void

пример вызова

() => inputText(t=>

{

t.className = bootstrapCss.form_control;

var dp = $(t).datetimepicker( { autoclose: true, format: "dd.mm.yyyy", language: "ru", todayBtn: true, startView: 2, minView: 2, showClear: true, showClose: true, pickTime: false }) .data('datetimepicker'); binder.BC(t, t=> binder.Data.BirthDay, t=> dp.getDate(), e=> { dp.setDate(binder.Data.BirthDay); }); dp.setDate(binder.srcData.BirthDay); })

Весь код примера

https://github.com/evgwpw/EvgenyVeprikov_cp/blob/master/bso/bso/scripts/typings/Samples/Binding1/binding1.ts

https://github.com/evgwpw/EvgenyVeprikov_cp/blob/master/bso/bso/html/Samples/Binding1/binding1.html
