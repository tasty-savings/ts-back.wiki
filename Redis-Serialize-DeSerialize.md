# 문제상황

Redis는 인메모리 Key-Value NoSQL 데이터베이스이다.

Redis는 byte array를 저장하지만, 따로 애플리케이션의 데이터를 `직렬화 / 역직렬화` 하는 기능을 제공하지 않는다.

그러므로 애플리케이션에서 `직렬화 / 역직렬화`를 담당해주어야한다.

RedisTemplate를 적용하는데 아래와 같은 오류가 나왔다.

```powershell
GET http://localhost:8080/api/food/search?food=temp

HTTP/1.1 500 

{
  "code": 500,
  "message": "Cannot deserialize"
}
```

<img width="997" alt="스크린샷 2024-11-11 오후 8 12 35" src="https://github.com/user-attachments/assets/1ce39b6e-eb91-4ed9-a752-1f946acf959c" />

→ 결국 `List<T>`를 하게 되면 타입 소거에 의해서 타입 정보가 직렬화/역직렬화 시 사라진다.

# Serialize / DeSerialize

Spring을 통해서 Redis에 저장할 때는 다음과 같이 직렬화/역직렬화를 해야 한다.

다음은 RedisTemplate 부분에서 설명하는 직렬화/역직렬화에 대한 설명이다.

### Spring Data Redis Document 발췌

> From the framework perspective, the data stored in Redis is only bytes. While Redis itself supports various types, for the most part, these refer to the way the data is stored rather than what it represents. It is up to the user to decide whether the information gets translated into strings or any other objects.
>
> 프레임워크 관점에서 Redis에 저장되는 데이터는 바이트뿐입니다. Redis 자체는 다양한 유형을 지원하지만 대부분의 경우 이는 데이터가 나타내는 내용보다는 데이터가 저장되는 방식을 나타냅니다. 정보가 문자열이나 다른 객체로 변환되는지 여부를 결정하는 것은 사용자의 몫입니다.
>
> In Spring Data, the conversion between the user (custom) types and raw data (and vice-versa) is handled by Spring Data Redis in the `org.springframework.data.redis.serializer` package.
>
> Spring Data에서 사용자(사용자 정의) 유형과 원시 데이터 간의 변환(또는 그 반대)은 `org.springframework.data.redis.serializer` 패키지의 Spring Data Redis에 의해 처리됩니다.


RedisTemplate에서 Serializer를 설정할 수 있다.

<img width="1064" alt="스크린샷 2024-11-07 오후 7 49 15" src="https://github.com/user-attachments/assets/1dcd61c5-3d03-4bf7-871d-efc2d1b67474" />


# Serializer 구현체 종류

## JdkSerializationRedisSerializer

JDK에서 기본으로 제공하는 자바 직렬화를 사용하는 구현체이다.

`JdkSerializationRedisSerializer`의 경우, Redis에 저장하고자 하는 데이터 객체가 모두 `java.io.Serializable` 인터페이스를 구현하고 있어야 한다.

> 예: `Person`, `User`, `Comment` 객체 모두 `Serializable`을 구현해주어야 한다.

### 단점

1. **버저닝 이슈**
   - 직렬화할 때의 멤버 변수 메타 정보와 역직렬화할 때의 메타 정보가 다르면 예외 발생.
   - 직렬화된 객체의 패키지 위치가 변경되면 역직렬화 실패.
2. **`Serializable` 지옥**
   - `Serializable`을 구현한 클래스만 직렬화/역직렬화 가능.
   - 복잡한 객체 그래프를 가진 경우 참조하는 모든 객체가 `Serializable`을 구현해야 함.
3. **용량 문제**
   - 메타 정보가 함께 저장되므로 용량 낭비가 발생.
4. **호환성 문제**
   - 자바 시스템에서만 직렬화/역직렬화 가능.

## GenericJackson2JsonRedisSerializer

Jackson 라이브러리를 사용한 Serializer.

### 장점
- 별도의 Class Type을 지정하지 않아도 자동으로 직렬화/역직렬화 가능.

### 단점
1. **버저닝 이슈**
   - 객체 패키지 정보가 변경되면 예외 발생.
2. **용량 문제**
   - `@class` 메타 정보로 인해 용량 낭비 발생.


## Jackson2JsonRedisSerializer

Jackson 라이브러리를 사용하는 `Jackson2JsonRedisSerializer`.

### 장점
- 메타 정보를 저장하지 않으므로 버저닝 및 용량 이슈 해결.

### 단점
- 항상 Serializer에 ClassType을 지정해야 함.


## StringRedisSerializer

String 값 그대로 저장하는 Serializer.

### 장점
- 버저닝 이슈와 용량 문제가 없음.

### 단점
- 직렬화/역직렬화 로직을 직접 구현해야 함.


# 정리

| Serializer                      | 메타정보 버저닝 이슈 | `serialVersionUID` 이슈 | 용량 이슈 | 호환성 이슈 |
|--------------------------------|---------------------|-------------------------|-----------|-------------|
| `JdkSerializationRedisSerializer` | O                   | O                       | O         | O           |
| `GenericJackson2JsonRedisSerializer` | O                   | X                       | O         | O           |
| `Jackson2JsonRedisSerializer`   | X                   | X                       | X         | X           |
| `StringRedisSerializer`         | X                   | X                       | X         | X           |


# 해결 방법

## 1차 해결

Wrapper Class를 만들어 1급 객체로 감싸 Redis에 저장.

### 기존 코드

```java
public record FoodInfoDto(
        @JsonProperty("foodName") String foodName,
        @JsonProperty("foodType") String foodType) {
} 

@Cacheable(cacheNames = "foodSearchCache", key = "#foodName")
@Override
public List<FoodInfoDto> searchFood(String foodName) {
    List<FoodInfo> byNameContaining = foodInfoRepository.findByNameContaining(foodName);
    return byNameContaining.stream()
            .map(info ->
                    new FoodInfoDto(info.getName(), null)
            ).toList();
}
```

### 변경 코드

```java
public record SearchFoodResponse(
        @JsonProperty List<FoodInfoDto> foodInfoDtoList
) {
}

public record FoodInfoDto(
        @JsonProperty("foodName") String foodName,
        @JsonProperty("foodType") String foodType) {
}

@Cacheable(cacheNames = "foodSearchCache", key = "#foodName")
@Override
// 1급 객체로 DTO를 감싸주었다.
public SearchFoodResponse searchFood(String foodName) {
    List<FoodInfo> byNameContaining = foodInfoRepository.findByNameContaining(foodName);
    List<FoodInfoDto> dtos = byNameContaining.stream()
            .map(info ->
                    new FoodInfoDto(info.getName(), null)
            ).toList();

    return new SearchFoodResponse(dtos);
}
```

### 문제점

- `GenericJackson2JsonRedisSerializer` 사용 시 `@class` 메타데이터가 저장되어 MSA 환경에서 사용 어려움.


## 새로운 시도: Custom Serializer

### Custom Redis Serializer 구현

```java
public class RedisGsonSerializer implements RedisSerializer {

    final Type type;
    final Gson gson;

    public RedisGsonSerializer(Type type) {
        log.info("<< GSON Init >>...type: {}", type);
        this.type = type;
        this.gson = new GsonBuilder()
                .registerTypeAdapter(Date.class, new UtcIsoDateAdapter())
                .create();
    }

    @Override
    public byte[] serialize(Object value) throws SerializationException {
        log.info("<< GSON Serialization >>...{}", value);
        return gson.toJson(value).getBytes();
    }

    @Override
    public Object deserialize(byte[] bytes) throws SerializationException {
        try {
            String s = new String(bytes, "UTF-8");
            log.info("<< GSON Deserialization >>...{} / {}", type, s);
            return gson.fromJson(s, this.type);

        } catch (JsonSyntaxException | UnsupportedEncodingException e) {
            throw new SerializationException(e.getMessage());
        }
    }

    public static Type asList(Class clazz) {
        return TypeToken.getParameterized(List.class, clazz).getType();
    }

    private class UtcIsoDateAdapter implements JsonSerializer<Date>, JsonDeserializer<Date> {
        final String ISO_DATE_FORMAT = "yyyy-MM-dd'T'HH:mm:ss.SSSXXX";
        final SimpleDateFormat dateFormat;

        public UtcIsoDateAdapter() {
            dateFormat = new SimpleDateFormat(ISO_DATE_FORMAT, Locale.getDefault());
            dateFormat.setTimeZone(TimeZone.getTimeZone("UTC"));
        }

        @Override
        public JsonElement serialize(Date src, Type typeOfSrc, JsonSerializationContext context) {
            String ds = dateFormat.format(src);
            log.info("< Serialize Date > {} / {}", src, ds);
            return new JsonPrimitive(ds);
        }

        @Override
        public Date deserialize(JsonElement json, Type typeOfT, JsonDeserializationContext context) throws JsonParseException {
            try {
                String ds = json.getAsString();
                log.info("< Deserialize Date > {}", ds);
                return dateFormat.parse(json.getAsString());

            } catch (ParseException e) {
                throw new JsonParseException(e);
            }
        }
    }
}
```

## 참고 자료

- [Spring Data Redis Template Documentation](https://docs.spring.io/spring-data/redis/reference/redis/template.html)
- [Redis Serializer 정리 블로그 1](https://bcp0109.tistory.com/384)
- [Redis Serializer 정리 블로그 2](https://mongsil-jeong.tistory.com/25)
- [Redis Serializer 종류 정리](https://github.com/binghe819/TIL/blob/master/Spring/Redis/redis%20serializer/serializer.md#2-serializer-%EA%B5%AC%ED%98%84%EC%B2%B4-%EC%A2%85%EB%A5%98)
