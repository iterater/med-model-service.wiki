## Класс ChPatModel

Класс [ChPatModel](https://github.com/iterater/med-model-service/blob/master/ch_pat_model.py) является базавым для всех моделей и содержит пять методов. 
Новая модель должна расширять класс ChPatModel и переопределять следующие методы:

### 1. Метод `def __init__(self)`

```
def __init__(self):
    self._model_description = 'Abstract model'
```
В данном методе **обязательно** нужно переопределить переменную `self._model_description`

### 2. Метод `def check_applicability(self, patient_dict)`

```
def check_applicability(self, patient_dict):
    '''Check for applicability of the model against particular patient described in patient_dict.'''
    pass
```
В данном методе при переопределении необходимо проверить, имеет ли данный пациент все необходимые признаки для предсказания. Необходимо возвращать **Boolean**.

### 3. Метод `def apply(self, patient_dict)`

```
def apply(self, patient_dict):
    '''Apply and extend the dictionary for a patient (patient_dict).'''
    return patient_dict.copy()
```
В данном методе выполняется предсказние для пациента и результат добавляется в словарь данных пациента `patient_dict` в одном из следующих [форматов](https://github.com/iterater/med-model-service/wiki/Формат-возвращаемого-значения).

Пример написания новой модели на основе класса `ChPatModel` можно посмотреть [тут](https://github.com/iterater/med-model-service/wiki/Создание-новой-модели).