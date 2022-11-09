When you are doing something in the global namespace it can be tricky to mock it in Typescript.  Here what we do is save a reference to the original window.location and spread it's values across a new object, substituting the values we want to tweak.

```typescript
import urlBuilder from './url'

let location: Location

describe('urlBuilder', () => {
  beforeEach(() => {
    location = window.location
    jest.spyOn(window, 'location', 'get').mockRestore()
  })

  test('given path, should return valid url', () => {
    const mockedLocation = {
      ...location,
      protocol: 'https:',
      host: 'www.google.com.au'
    }
    jest.spyOn(window, 'location', 'get').mockReturnValue(mockedLocation)
    const expectedUrl = 'https://www.google.com.br/faq'
    const result = urlBuilder('/static/faq')
    expect(result).toBe(expectedUrl)
  })
})

```