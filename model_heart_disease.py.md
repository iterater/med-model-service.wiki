```
import pickle
from ch_pat_model import ChPatModel


class HeartDiseaseModel(ChPatModel):
    def __init__(self):
        super().__init__()
        self._model_description = 'Определение наличия заболеваний сердца'

        # Feature order for model, don't change
        self.cols_for_model = [
            'age',
            'sex',  # перевод из строки в 0, 1
            'chest_pain_type',  # новый параметр string
            'mean_sbp',
            'total_cholesterol',  # нужно перевести из ммоль/л в мг/дл
            'fbs',  # нужно перевести из ммоль/л в мг/дл и проверить, что > 120
            'resting_electrocardiography',  # новый параметр
            'maximum_heart_rate',  # новый параметр
            'stenocardia',  # перевод из Boolean в 0, 1
            'st_depression',  # новая перменная float
            'st_slope',  # новая переменная строки
            'colored_vessels',  # новая перемнная 0, 1, 2, 3
            'myocardial_perfusion',  # новая переменная строки
        ]
        self.feature_coding = {
            'sex': dict(zip(['female', 'male'], [0, 1])),
            'chest_pain_type': dict(
                zip(
                    ['typical angina',
                     'atypical angina',
                     'non-anginal pain',
                     'asymptomatic'
                     ],
                    [0, 1, 2, 3]
                )
            ),
            'resting_electrocardiography': dict(
                zip(
                    ['normal',
                     'having ST-T wave abnormality',
                     'left ventricular hypertrophy'
                     ],
                    [0, 1, 2]
                )
            ),
            'st_slope': dict(
                zip(
                    ['upsloping', 'flat', 'downsloping'],
                    [0, 1, 2]
                )
            ),
            'myocardial_perfusion': dict(
                zip(
                    ['None', 'normal', 'fixed defect', 'reversable defect'],
                    [0, 1, 2, 3]
                )
            )

        }

        self.feature_translation = {
            'total_cholesterol': self.translate_cholesterol,
            'fbs': self.translate_fbs
        }

        self.result_name = 'states'
        self.dt_path = 'HeartDiseaseClassifier/dt_heart_disease.sav'
        self.heart_disease_model = pickle.load(open(self.dt_path, 'br'))

    @staticmethod
    def translate_cholesterol(value):
        return value / 0.02586

    @staticmethod
    def translate_fbs(value):
        return value * 18 > 120

    def check_applicability(self, patient_dict):
        return all(
            map(
                lambda col: col in patient_dict and patient_dict[col] is not None,
                self.cols_for_model
            )
        )

    def code_feature(self, col_name, value):
        if value is None:
            raise ValueError
        if self.feature_coding.get(col_name):
            return self.feature_coding[col_name][value]
        if self.feature_translation.get(col_name):
            return self.feature_translation[col_name](value)
        return value

    def apply(self, patient_dict):
        try:
            feature_vector = [
                [self.code_feature(col, patient_dict[col])
                 for col in self.cols_for_model]
            ]

        except ValueError:
            return patient_dict

        heart_disease_is = self.heart_disease_model.predict(feature_vector)[0]

        res_dict = patient_dict.copy()
        if self.result_name not in res_dict:
            res_dict[self.result_name] = []

        my_prediction = {
            'title': 'Наличие заболеваний сердца',
            'top_comment': 'Информация',
            'color': 'green',
            'source': 'Используется предсказательная модель (достоверность 99%)',
            'value': None,
            'comment': None,
        }

        if heart_disease_is:
            comment = 'Пациент склонен к заболеваниям сердца'
        else:
            comment = 'Пациент не склонен к заболеваниям сердца'

        value = 'Есть' if heart_disease_is else 'Отсутствует'

        if heart_disease_is:
            comment += '. Необходимо провести дополнительные скрининговые обследования'
        my_prediction['value'] = value
        my_prediction['comment'] = comment

        res_dict[self.result_name].append(my_prediction)
        return res_dict
```