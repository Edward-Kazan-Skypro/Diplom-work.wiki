                                             Технические задачи для команды

Этап V. Сохранение и получение картинок

На данном этапе нужно реализовать передачу картинок на фронт и сохранение картинок в бэкенд-часть проекта.

Ниже вы найдете пример хранения картинок в БД (аннотация @Lob). Вам нужно добавить передачу картинок в контроллер и также реализовать возможность скачать эти картинки из вашего приложения.

Итогом данной задачи будет возможность фронта сохранить картинку, а потом отобразить картинку в списках объявлений и у пользователей.

 

Рекомендации по выполнению этапа V

Ниже пример кода, который позволяет сохранять картинки:

// entity c картинкой
@Entity 
public class AdsEntity {
    @Id
    private String id;    
// как описать хранение картинки в Entity    
@Lob
    private byte[] image;
    public AdsEntity() {
    }
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || Hibernate.getClass(this) != Hibernate.getClass(o)) return false;
        AdsEntity adsEntity = (AdsEntity) o;
        return id != null && Objects.equals(id, adsEntity.id);
    }
    @Override
    public int hashCode() {
        return getClass().hashCode();
    }
    public String getId() {
        return this.id;
    }
    public byte[] getImage() {
        return this.image;
    }
    public void setId(String id) {
        this.id = id;
    }
    public void setImage(byte[] image) {
        this.image = image;
    }    public String toString() {
        return "AdsEntity(id=" + this.getId() + ", image=" + java.util.Arrays.toString(this.getImage()) + ")";
    }
}
Ниже пример кода, который позволяет сохранять картинки в БД:

// ниже код для примера сохранения картинки в БД
@PostMapping("/upl")
public String saveAds(@RequestParam MultipartFile image) {
    AdsEntity entity = new AdsEntity();
    try {
        // код, который кладет картинку в entity
        byte[] bytes = file.getBytes();
        entity.setImage(bytes);
    } catch (IOException e) {
        throw new RuntimeException(e);
    }
    entity.setId(UUID.randomUUID().toString());
    // код сохранения картинки в БД
    AdsEntity savedEntity = repository.saveAndFlush(entity);
    return savedEntity.getId();
}
Этот код можно скопировать и потренироваться на нем. В итоге его надо поправить. Например, сейчас явно весь код написан в методе контроллера, в итоговом варианте всё должно быть разделено по слоям.

Для того чтобы передать картинку фронту, нужно в dto-классе в поле, которое отвечает за картинку, передать ссылку на image, по которой фронт может получить картинку. Также написать метод контроллера, который будет ее отдавать.

Пример:

// produces в аннотации GetMapping нужно указать для того, чтобы браузер понимал, что передается картинка
@GetMapping(value = "/images/{id}/", produces = {MediaType.IMAGE_PNG_VALUE})
public byte[] getImage() {    
		//тут пишем код, который вытаскивает entity из базы
    return entity.getImage();
}
URL метода в контроллере можете придумать свой. Важно, чтобы по нему вы могли достать картинку из БД.