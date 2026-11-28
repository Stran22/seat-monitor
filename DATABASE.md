# База данных

MySQL 8.0.46 (по контексту проекта). Таблица biyskteatr, структура подтверждена SHOW FULL COLUMNS 29.11.2026. Закрытые реквизиты не публикуются.

| Поле | Тип | NULL / default |
|---|---|---|
| id | int PK auto_increment | NO |
| event_id | int | NO |
| date | date | NO |
| date_rus | varchar(100) | NO |
| time | time | NO |
| slug | varchar(255) | NO |
| min_price | int | NO |
| max_price | int | NO |
| url | varchar(255) | NO |
| url_buyticket | varchar(255) | YES / URL источника |
| premera | varchar(150) | NO |
| tickets_place | enum('есть','нет','уточняется') | NO / есть |
| time_stop | time | YES |
| update_last | timestamp | NO / CURRENT_TIMESTAMP |
| free_seats_count | int | YES / NULL |
| sold_seats_count | int | YES / 0 |
| last_ticket_update | timestamp | YES / NULL |
| performing_organization_id | int | YES |
| is_guest_performance | tinyint(1) | NO / 0 |
| guest_venue | varchar(255) | YES |
| is_published | tinyint(1) | NO / 1 |
| display_label | enum('none','premiere','replacement') | NO / none |
| replacement_note | varchar(255) | YES |
| replaced_play_id | int | YES |

Связь с biyskteatr_name по event_id=id проверена SELECT JOIN; наличие FK не подтверждено. API пишет free_seats_count, sold_seats_count, tickets_place, last_ticket_update. MySQL по умолчанию MSK +03:00; API устанавливает +07:00 только для своей сессии. Дата и время сеанса местные. TIMESTAMP преобразуется при чтении. Глобальные настройки не менять.
