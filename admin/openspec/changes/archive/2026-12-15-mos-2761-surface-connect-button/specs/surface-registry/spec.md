# Spec Delta

## ADDED Requirements

### Requirement: Surface registration action follows confirmed permissions

Реестр «Поверхности» SHALL показывать кнопку «Подключить поверхность» администратору платформы и владельцу поверхности, когда их подтверждённые permissions дают права просмотра и создания поверхностей по `control-center-permissions`. Видимая кнопка SHALL открывать мастер регистрации по `/surfaces/new` мышью и с клавиатуры.

#### Scenario: Surface owner can open registration

- **GIVEN** подтверждён профиль `TSAM.Владелец поверхности` со скоупами `surface:self` и `team:self` и правами `TSAM.Surface:view` и `TSAM.Surface:create`
- **WHEN** пользователь открывает реестр «Поверхности»
- **THEN** видна кнопка «Подключить поверхность»
- **AND** пользователь может перевести на неё фокус и открыть мастер регистрации с помощью Enter

#### Scenario: Platform administrator can open registration

- **GIVEN** подтверждён профиль «Администратор платформы» с правами просмотра и создания поверхностей
- **WHEN** пользователь открывает реестр «Поверхности»
- **THEN** видна кнопка «Подключить поверхность» и при нажатии открывается мастер регистрации

#### Scenario: Registry access without creation permission

- **GIVEN** подтверждённый профиль может просматривать поверхности, а его permissions не дают права создания
- **WHEN** пользователь открывает реестр «Поверхности»
- **THEN** реестр доступен, кнопка «Подключить поверхность» отсутствует
