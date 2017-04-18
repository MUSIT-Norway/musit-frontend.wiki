```
import MusitNode from '../../../models/node';
import { Observable } from 'rxjs';
const diff = require('deep-diff').diff;

describe('MusitNode.getNodes', () => {
  it('should generate proper url and return correct response', (done) => {
    const serverResponse = {
      totalMatches: 1,
      matches: [
        {
          id: 1,
          nodeId: '1234',
          name: 'Test',
          type: 'Room'
        }
      ]
    };

    const ajaxGet = (url) => {
      expect(url).toBe('/api/storagefacility/museum/99/storagenodes/45/children?page=1&limit=25');
      return Observable.of({ response: serverResponse });
    };

    const params = {
      id: 45,
      page: 1,
      museumId: 99,
      token: '123456'
    };

    MusitNode.getNodes(ajaxGet)(params).subscribe(
      (res) => {
        const difference = diff(res, serverResponse);
        if (typeof difference === 'undefined') {
          done();
        } else {
          fail('Wrong result: ' + JSON.stringify(difference));
        }
      },
      (e) => fail(e)
    )
  });
});
```