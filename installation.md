To install this library, run:

    $ npm install ords

To import it to your project:

    const ords = new Ords([ModelConfigs]);

A model config looks like:

    export class User extends Model {
    }

    export const UserModelConfig = {
        name: 'user',
        model: User,
        relations: [RelationConfig]
    }