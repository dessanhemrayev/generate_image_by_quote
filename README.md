# FusionBrain Image Generator

This Python script generates AI-powered images from random quotes using the FusionBrain API. It fetches inspirational quotes and transforms them into visual art through stable diffusion technology.

## Features

- Fetches random quotes from an external API
- Generates high-quality images (1024x1024 by default) using AI
- Automatic retry logic for image generation
- Fallback mechanism for quote retrieval failures
- Robust error handling for API interactions
- Saves generated images to the fixed `daily_quote.jpg` filename

## Prerequisites

1. **FusionBrain API Access**:
   - Sign up at [FusionBrain](https://fusionbrain.ai/)
   - Obtain your API key and secret

2. **Python Requirements**:
   - Python 3.12+
   - Required packages are pinned with hashes in `requirements.lock`

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/fusionbrain-image-generator.git
cd fusionbrain-image-generator
```

2. Install dependencies:
```bash
pip install --require-hashes -r requirements.lock
```

3. Set your API credentials as environment variables:
```bash
export FUSIONBRAIN_API_KEY="your_api_key_here"
export FUSIONBRAIN_SECRET_KEY="your_secret_key_here"
```

## Usage

Run the script directly:
```bash
python main.py
```

The script will:
1. Fetch a random quote
2. Generate an AI image based on the quote
3. Save or replace `daily_quote.jpg` and update the image date in this README

## Daily Automation

The GitHub Actions workflow runs daily at 10:23 UTC and can also be started manually. Add `FUSIONBRAIN_API_KEY` and `FUSIONBRAIN_SECRET_KEY` under the repository's **Settings > Secrets and variables > Actions**. If image generation is unavailable, the README displays the quote as text instead. The workflow commits the image or quote and the updated date to the repository.

Example output:
```
Image generated successfully!
```

## Configuration Options

You can customize the script by modifying these parameters:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `width` | 1024 | Image width in pixels |
| `height` | 1024 | Image height in pixels |
| `num_images` | 1 | Number of images to generate |
| `max_attempts` | 10 | Max status check attempts |
| `delay` | 10 | Seconds between status checks |

Example customization:
```python
# In generate_image() call:
uuid = api.generate_image(
    quote, 
    pipeline_id,
    num_images=2,
    width=768,
    height=768
)
```

## Error Handling

The script handles various error scenarios:
- Network failures during API calls
- Invalid API credentials
- Image generation failures
- Empty quote responses
- Timeouts during processing

Example error messages:
```
API request failed: 401 Client Error: Unauthorized
Processing error: Image generation failed
```

## Example Output

<!-- DAILY_IMAGE_START -->

<pre>Непослушная дочь. Одна девушка поругалась со своими родителями. Она хотела пойти на вечеринку с подругами, но ее родители, которые очень беспокоились за неё, не позволили ей это сделать. Девушка ворвалась в свою спальню и захлопнула за собой дверь. Вечером того же дня, она решила улизнуть из дома и пойти на вечеринку без ведома родителей. Девушка оделась и выскользнула из окна своей спальни, и направилась к дому своих друзей. Показать полностью.. На вечеринке, девушка познакомилась с парнем, который был на несколько лет старше ее. Они долго разговаривали и она нашла его очень привлекательным. Он несколько раз рассмешил её. Парень выпил лишнего, но, когда он предложил девушке пойти на другую вечеринку поблизости, она с радостью согласилась. Когда они вышли из дома, и парень подошёл к своей машине, он споткнулся. Девушка заметила, что он сильно пьян, и уже стала сомневаться, стоит ли садиться к нему в машину. Но, когда она попыталась сказать об этом, он просто рассмеялся над ней и сказал не быть такой глупышкой. Ускоряясь по шоссе, парень обнял её за плечи. Он не обращая внимания на дорогу и вёл машину, как сумасшедший. Она просила его снизить скорость, но он не слушал её. Вдруг, её ослепили фары встречной машины. Парень случайно выехал на полосу встречного движения. Она едва успел закричать, и их автомобиль врезался во встречную машину. Когда девушка очнулась, она оказалась на больничной койке. Ей было ужасно больно, и она не могла двигать руками и ногами. Медсестра сказала, что она выжила после лобового столкновения. Девушка поинтересовалась, что стало с парнем, который вёл их машину, серьёзно ли он травмирован. Медсестра, что он умер мгновенно при ударе. Когда девушка спросила про пассажиров другого автомобиля, медсестра ответила, что они тоже погибли в аварии. Девушка заплакала. Ее тело было охвачено болью, а душу терзало чувство вины. Она поняла, что умирает. Сжав руку медсестры, она попросила передать её последние слова родителям. “Просто скажите им, что я сожалею”- прошептала девушка. “Мне очень жаль, что я ослушалась их, и скажите им, что я их очень люблю. Пожалуйста, скажите им. Вы ведь скажете?” Медсестра не ответила. Она только опустила голову и держала девушку за руку. Через несколько минут девушка умерла. Врач, который был рядом, подошел и спросил медсестру, почему она не стала отвечать на последний вопрос девушки. “Я не знаю, что сказать”- вздохнула медсестра. “Я не хотела говорить ей, что люди, погибшие во встречном автомобиле, были её родителями”.</pre>

Last updated (UTC): 2026-12-05
<!-- DAILY_IMAGE_END -->

## Troubleshooting

1. **Authentication errors**:
   - Verify `FUSIONBRAIN_API_KEY` and `FUSIONBRAIN_SECRET_KEY`
   - Ensure your FusionBrain account is active

2. **Long processing times**:
   - Increase `max_attempts` and `delay` parameters
   - Check FusionBrain service status

3. **Empty quote fallback**:
   - The quote API might be temporarily unavailable
   - Script will use "Sun in sky" as default prompt

## License

This project is provided as-is without license. Please respect FusionBrain's API terms of service.

## Credits

- Quote API: [quotes.to.digital](https://quotes.to.digital)
- Image Generation: [FusionBrain AI](https://fusionbrain.ai/)
