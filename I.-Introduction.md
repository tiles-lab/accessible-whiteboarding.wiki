[Miro](https://www.miro.com) is a white boarding application used for virtual collaboration. It is commonly used in educational settings.

Title II of the American Disabilities Act (ADA) stipulates that all public colleges and universities should comply with a requirement that website, mobile applications, and “other digital tools” should be fully accessible to individuals with disabilities. Despite its use in higher education, Miro is not fully accessible to blind or low vision (BVI) users.

# Concept Mapping

Concept mapping is a form of diagramming where users organization information and ideas. Users typically collect ideas in some sort of circle or box shape and connect these ideas using arrows. The following image depicts an example of a concept map:

![image.png](attachment:a3e9f7f3-3dc9-4dda-afe0-e01a77c0f3dd:image.png)

# Intended Use of the Prototype

The goal of this application is to create a bridge for BVI users to interact with whiteboards in Miro. Specifically, this application seeks to allow BVI users to implement and interact with concept maps in Miro. The application exists as a panel that users can install and operate from within their Miro window. This panel application can be used in tandem with the broader Miro application itself.

# Miro Web SDK

Miro offers both a [web SDK](https://developers.miro.com/docs/miro-web-sdk-introduction) and a RESTful [API](https://developers.miro.com/docs/miro-rest-api-introduction) to developers. This application relies solely on the web SDK and does not make use of the API.

The web SDK enables a broad range of functionality. This application currently uses the SDK to create, read, update, and delete board items and connections; automatically sync the board when new items are added or existing items are deleted; and operate modals and panels.

| Relevant Area | SDK Documentation Link |
| ------ | ----------- |
| CRUD actions involving board items | [Board documentation](https://developers.miro.com/docs/websdk-reference-board) |
| Modals | [Board UI documentation](https://developers.miro.com/docs/websdk-reference-ui) |

## Known Limitations

- Although the API allows users to retrieve the name of the current board, the web SDK does not currently permit this.
- The web SDK provides an [experimental method for updating a board](https://developers.miro.com/docs/websdk-reference-ui#experimentalitemsupdate-event) when any item on the board has changed. However, this method limits the definition of an item update to a change in an items dimensions or placement.